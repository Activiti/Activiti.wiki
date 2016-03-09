## Main Idea

"If a job is in ACT_RU_JOB, it is executable"


## New tables

* ACT_RU_LOCKED_JOB
* ACT_RU_FAILED_JOB
* ACT_RU_TIMER_JOB
* ACT_RU_DEAD_JOB


## Async service task job

Default behaviour:
* async executor is enabled -> lock_time is set and it's inserted into ACT_RU_LOCKED_JOB and immediately passed to the executor. At the end the job is deleted from ACT_RU_LOCKED_JOB.
* async executor is disabled -> it's inserted into ACT_RU_JOB
	
* Job fails
  * Removed from ACT_RU_LOCKED_JOB and moved into ACT_RU_FAILED_JOB with a due_date (cooldown period) of configurable wait time

* There is a 'cleanup thread' on ACT_RU_FAILED_JOB -> selects jobs where duedate < now (db index on duedate?) 
  * async executor is enabled -> lock_time is set and it's inserted into ACT_RU_LOCKED_JOB and immediately passed to the executor
  * async executor is disabled -> it's inserted into ACT_RU_JOB
  * Lock time is expired (due to server crash)
      * this very same thread needs to check ACT_RU_LOCKED_JOB where lock_time < now 
        * async executor is enabled -> lock_time is set and it's inserted into ACT_RU_LOCKED_JOB and immediately passed to the executor
        * async executor is disabled -> it's inserted into ACT_RU_JOB
	
	* Queue is full -> inserted into ACT_RU_JOB
	* What if retries is used up?
		* Have a new table ACT_RU_DEAD_JOB and insert them
	
	
* Timer job		
  * separate table: insert into ACT_RU_TIMER_JOB
  * a new thread picks up jobs from ACT_RU_TIMER_JOBS and moves them into ACT_RU_LOCKED_JOB or ACT_RU_JOB
    * async executor is enabled -> lock_time is set and it's inserted into ACT_RU_LOCKED_JOB and immediately passed to the executor. At the end the job is deleted from ACT_RU_LOCKED_JOB.
    * async executor is disabled -> it's inserted into ACT_RU_JOB
  * timer fails -> same logic as service task
			
			
Runnables?
* Job execution: pick up a job/batch of jobs from ACT_RU_JOB (no where clause!)
* Cleanup thread: works both on ACT_RU_FAILED_JOB / ACT_RU_LOCKED_JOB
* Timer move thread: moves jobs from ACT_RU_TIMER_JOB where due_date < now	


Query api (v6)?
* Breaking change: split up between async jobs / timers in the API too. 
** withException -> go to failed jobs queue
** noretrieslet -> go to dead jobs table
* New query API for failed jobs
** Offering similar methods 
* Query api's DO NOT MIX both job types!


activiti5-compatibility?
* breaking API changes

	