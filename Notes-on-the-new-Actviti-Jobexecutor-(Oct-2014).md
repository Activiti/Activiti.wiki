DEPRECATED: These are docs about an intermediate prototype, not the new AsyncExecutor impl!

# Intro

This article describes a first performance test done with the new job executor implementation (october 2014).

The reason for starting the new implementation was that we were contacted by a company using Activiti which had performance issues with the current (version 5.16.3) version  in very high concurrency situations (multiple job executor nodes, heavy throughput). After analysis, it was found that the locking of jobs was the main culprit of the low throughput. This was also shown in the high amount of optimistic locking exceptions that happened.

# New implementation

So, the main performance bottleneck we want to solve with this new implementation is that job executors waste time trying to lock jobs before executing them. The current job executor will always try to lock a job first (by writing a lock owner to the job row) one by one before executing it. While this is safe, it doesn't scale that well horizontally in a clustered environment. This locking is of course done by all job executor nodes in the cluster, which explains the contention. This is what we need to avoid.

The new implementation is actually conceptually simpler in its approach and logic (but often in algorithms simple wins :-) ). One job executor node works as follows (conceptually, there are many small details and caveats to the actual implementation of course - certainly around the area where we spent more memory than before to remember which jobs were recently executed on a given node - which is crucial to the algorithm).

In a never ending loop:

1. Try to write the unique UUID of the job executor into **as many job rows** (big difference with original) as possible (UPDATE JOB set LOCK_OWNER_ = 'xxx' where LOCK_OWNER_ = null'). This is called 'acquiring' in the code. If nothing found, thread sleeps for a configurable amount of time. 
2. Fetch a batch (size is configurable) of jobs with the UUID. If none found, go back to step 1.
3. Put them one by one a blocking queue. A thread pool is configured to take work from this queue. 
4. Go back to step 2

Concurrently, there is a thread that awakes once in a while to 'unlock' jobs. These are jobs that were locked by a node, but the job hasn't been executed for x minutes (configurable). This could be for example due to a job executor crashing or going down.

It is easy to see the approach is conceptually simpler than the current implementation, but it is also easy to understand why this works better in a clustered environment. 

More specifically, if one job executor thread pool is busy executing a batch of 'owned' jobs, it will not acquire any new jobs. All the other job executor nodes that are free can now acquire jobs in the meantime. As such, fast job executors (better hardware, larger thread pool, ...) can acquire and execute a lot more jobs than their slower brethren.

The only downside to this algorithm (as far as we can see now) is that, if the job table has a lots of entries, the first job executor on bootup will claim them all leaving nothing for the others. But that on itself is not such a problem. In a live system, new jobs will be created, which will be picked up by the other job executor nodes while the first one is busy with its large batch of acquired jobs.


# Testing it out

We created a simple test application that can be ran on multiple nodes. The code can be found here: [https://github.com/jbarrez/activiti-improved-jobexecutor-demo](https://github.com/jbarrez/activiti-improved-jobexecutor-demo)

It contains a producer node (job-creator), that creates simple process instances with an async service task (and thus a job),
and a consumer node, that simply boots up a proces engine with the new job executor implementation and prints out how many jobs it executed.

You also need the latest build of Activiti in your local maven repo. Simply clone the Activiti repo ([https://github.com/Activiti/Activiti](https://github.com/Activiti/Activiti)) and execute '_mvn -Pcheck clean install -DskipTests_'.
 
Change settings in the _activiti_job_creator.cfg.xml _(job creator node) and _activiti_with_jobexecutor.cfg.xml_ (job executor) to match your database. You can also change the threadpool, db connection pool settings, etc. here.Build it by executing '_mvn clean package shade:shade_'. This will create an executable jar in the target folder.

To run the job creator node, execute

_java -jar -Xms1024M -Xmx2048M activiti-jobexecutor-demo.jar job-creator 100000_

To run one job executor node, execute

_java -jar -Xms1024M -Xmx2048M activiti-jobexecutor-demo.jar job-executor 100000_

Note that these numbers at the end (the number of jobs to handle) needs to match!
You typically need on producer node and can have as many job executor nodes as you want to test out the scalability of the new implementation.

# Results

The first measurements here were done on a 'home network' with some older machines:

* 5y old Ubuntu box (AMD 4 core, 8Gb RAM) (linux_box)
* 4y old macbook (2 core, 4Gb RAM) (4y_old_macbook)
* 1 month old macbook (8 core, 16Gb RAM) (new_macbook)

Not the best setup in the world, but the main point to test out is the horizontal scalability.


## TEST 1


* New jobexecutor impl, 100 000 jobs
* 2 threads generate new jobs (job creator is new_macbook)
* new_macbook as db server

Settings
	* queuesize: 100
	* max connections: 500
	* max threadpool: 400
	* keepalivetime: 5s
	* batchsize: 500


Two concurrent job executor nodes:

* linux_box  -> **326 jobs / s  (60302 jobs executed)**
* 4y_old_macbook -> **216 jobs / s (39698 jobs executed)**
	
	
## TEST 2

* same setup as in test 1, but with current job executor (Activiti version 5.16.3) ('old' job executor impl) ! 

* But now only 10K jobs (takes to long otherwise. Didn't have the patience)

Two concurrent job executor nodes:
* linux_box  ->  **41 jobs / s (5420 jobs executed)**
* 4y_old_macbook -> **35 jobs / s (4580 jobs executed)**
	
So this is our baseline with the current version. 
It is clear the new version is faster by a large factor :-)		
	
	
## TEST 3

* In some test case, we saw an exception around the db id generation (it does this in a new transaction, which sometimes stalls the execution).
* same setup as in test 1, but now with UUID db id generator (see Activiti docs)


Two concurrent job executor nodes:
* linux_box  ->  309 jobs / s (54922 jobs executed)
* 4y_old_macbook -> 257 jobs / s (45078 jobs executed)		
	
Pretty much the same numbers. But the UUID id generator is known to be superior in high concurrency. And it is good to see the impact on performance for using it is minimal to non-existant.	
	
	

## TEST 4

* same setup as in test 3, but now with 4 threads generating jobs


Two concurrent job executor nodes:
* linux_box  ->  401 jobs / s (70571 jobs executed)
* 4y_old_macbook -> 168 jobs / s (29429 jobs executed)		



## TEST 5

* same setup as in test 3, but now with 10 threads generating jobs


Two concurrent job executor nodes:
* linux_box  ->  207 jobs / s (61875 jobs executed)
* 4y_old_macbook -> 158 jobs / s (38125 jobs executed)	

Notes	
* VERY slow start. With 10 threads -> quickly +10K jobs in db
* First node takes all of these: takes a while to process
* meantime, 10 threads keep pounding db with new jobs
* After a while, back on speed with same performance


## TEST 6


* same setup as in test 3 (UUID, 4 threads), but now with new settings

Updated settings
	> * queuesize: 1000
	* max connections: 500
	> * max threadpool: 500
	* keepalivetime: 5
	* batchsize: 500



Two concurrent job executor nodes:
* linux_box  ->  338 jobs / s (65549 jobs executed)
* 4y_old_macbook -> 179 jobs / s (34451 jobs executed)	
	
	
Notes:
* Queuesize / threadpool settings are very sensitive ... and not always logical (we would expect bigger queue and more threads is better, right. But it depends on the type of work as proven here)
	
	

## TEST 7


* same setup as in test 6, but for the fun of it, the database machine is now also running a job executor


BUT: Had to lower connection pool settings to max 300! Little mysql on os x couldn't cope anymore :(


Three concurrent job executor nodes:
* linux_box  ->  133 jobs / s ( 28950 jobs executed)
* 4y_old_macbook -> 149s ( 32071 jobs executed)		
* macbook ->  181 jobs / s (38979 jobs executed)	
	
* Newest macbook being the fastests here ... proves my hardware to test on sucks :( (cause the new_macbook was already maxing on mysql process CPU usage before, and it still wins from the other two machines)
* Note that the lower connection pool seriously hinders the throughput here!
* But the point about horizontal scalability gets accross



## TEST 8


* 6 threads producing jobs
* Settings
	* queuesize: 400
	* max connections: 500
	* max threadpool: 400
	* keepalivetime: 5s
	* batchsize: 100


Two concurrent job executor nodes:
* linux_box  ->  356 jobs / s ( 58200 jobs executed)
* 4y_old_macbook -> 258 jobs / s ( 41800 jobs executed)		
	
* queuesize == max threadpool + smaller batch size (more requests, but less fetched) == better result!


Same settings, added DB index on DUEDATE_:

Two concurrent job executor nodes:
* linux_box  ->  339 jobs / s ( 55137 jobs executed)
* 4y_old_macbook -> 280 jobs ( 44863 jobs executed)	
	
.. slightly better ... but maybe  just random variety?

so tried it with 10 threads producing jobs:
Two concurrent job executor nodes:
* linux_box  ->  181  jobs / s (55925  jobs executed)
* 4y_old_macbook -> 144 jobs / s ( 44075 jobs executed)	
	
* Not enough job executors to keep up with the load in the beginning! The job executors slowly get to their normal speed at the end though, but they do sweat in the beginning to keep up with the first huge batches (the job creator is started a bit earlier than the job executors)

So ... if that is true, let's hit it with **1 MILLION** jobs instead of 100 000:

Two concurrent job executor nodes:
* linux_box  ->   302 jobs / s ( 590436 jobs executed)
* 4y_old_macbook -> 210 jobs /s ( 409564  jobs executed)
	
* Yay, back to original speed. Which proves the point above that we saw it getting back to its 'regular' throughput after processing the initial huge batches.
	

## Test 9

In this test, only the new_macbook is used, both for database and for job executor.
The database jdbc url is using localhost (no network). Job acquisition wait time set to 50 ms (normally 5 sec, but skews the results when it sleeps already once).

Result:
* 681 jobs / second
	

# Conclusion

The new job executor is far superior in its implementation. It is way faster in single node execution. But is also scales a lot better due to removing any contention for the locks.
It is to be expected this new implementation will be the default in Activiti soon.

Of course, a lot is missing in the current implementation. But none of these have influence on the core execution algortihm as tested above:

* Unlock of jobs after x minutes
* exclusive jobs (we will solve this way better than the current implementation by having a lock on the process instance row)
* suspended jobs don't work yet
* documentation


# Future TODO

Test it on decent hardware! It will be awesome.

And of course implement the stuff missing noted above.