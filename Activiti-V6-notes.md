# Tech debt

* Plenty of TODO's in the code. Revise and remove all of those.
* Move to 4 spaces instead of 2 at a certain point
* Check impact of LogMDC on engine execution. Parked it for now.


# Core engine

* Discuss:  getNumberOfActiveChildExecutionsForExecution in EndExecutionOperation. Do we need to put that in the db as a column (the is_boundary_event)
* Use the UUID db generator by default
  * Do check the performance impact. Maybe there are alternatives (creating a pool of ids up front/async/...?)?
* Revise and discuss number of operations: is EndExecution/DestroyScope needed? Try to get to the minimal number of operations or split up in smaller ones?
* Revise event dispatching
  * Now the if(isEventDispatchEndabled) is everywhere. Should become a oneliner.
* Discuss: expressions at parse time vs at runtime?
* Think about exposing command context and process engine config in ActivityBehavior instead of threadlocal
* Revise methods on Process for searching elements. Always a for loop? Maybe put elements in a map for faster lookup?
* Revise TaskDefinitionParser and TaskDefinition concept. The concept is not needed anymore.
* Post deploy behaviour? Instead of big if-else (eg timer start). Should behaviours have a post-deploy method?
* Should firing of ExecutionListeners be another Operation? 
* Discuss: instance vs reuse for Java delegates
  * Or allow both, configurable in process definition
* Discuss: instance vs reuse for listeners. In v6 now is NEW instance!
* We need an easier way of adding executing listeners at runtime through parse handlers
* Disable events firing by default if it's on
  * Group events in groups to disable/enable groups easily
* Parallel GW -> locking which goes directly to db, such that a retry can be built in directly in the behaviour.
* Discuss if ExecutionTree needs to be rewritten, ie using ExecutionEntities, this does mean we need to keep those on the entity itself (the children/parent) and they can be null sometimes? (unless we always preload the tree?)
* Try out a static map of commands, which can easily be overridden by users
* Execution tree fetching 
  * Always? Configurable?
  * Caching? With timestamp check on the root proc instance ... has optimistic locking consequences.
* Add hookpoints for various lifecycle events
  * pre/post transaction commit
  * pre/post execution listener
  * Think about more lifecycle hookpoints
* Provide easier access to extension elements, now the BPMN model is prominent.
* Add helper method/class to select a certain sequence flow easily in a JavaDelegate (see ThrowsExceptionBehavior)
* Parallel join: default async true/exclusive true? With automatic retry (configurable # /  wait time)?
* Allow for way/hook point to queue non-transactional stuff until the transaction is committed (eg email)


# Unit testing

* Move all unit tests to new AbstractActivitiTestCase
* Have a way to enable 'debug' mode that displays agenda operations, timings, and sql queries. Ideally a report on how much % of time is spent in logic vs % in db.
* Currently, writing a unit test involves creating a process, putting it in the right place and running a certain path in the process. A very good addition would be to have a 'meta-notation' (maybe based on annotations) for describing an expected path (similar to bringing the process instance to a certain place in the process).This way, more complex processes can just be created in the modeler, dropped in a unit test and described what is expected.
* The chaos monkey. Who tries to find himself a way to the end of the process instance. Maybe the chaos monkey needs to be a unit test code generator, maybe not.



# Variables

* Variable scopes: think about local, but also scoped (subprocess, callactivity)
* Native json variable support
* Variables multi instance: mapping? Create a transformation handler that is called automatically at end
* Transient variables
* System variables


# Persistence

* Bulk delete for all entities. Disabled now as it didn't work properly on MySQL
* IsDeleted() toevoegen op alle entities. Use it when trying to do a delete. Saves some processing power later on the way.
* Avoid delete queries that do nothing
  * Keep track how many tasks/jobs/... exist for a given process instance. Will have impact on optimistic locking.

# Scripting

* Add Rhino integration. Stop depending on JDK javascript engine, too much troubles with that between JDK versions.


# Dynamic process definitions

* Dynamic task/subprocesses
* Dynamic creation of new process definition at runtime. Is it a new entry in the proc def table? Would be powerful.


# History

* Is ActivityInstanceEndHandler needed (and similar handlers)? Bake it in directly? Would probably be better.
  * History has proven that it's not a good idea. Refactor!
* Store start time / end time on every historic element. Now it's mixed and not consequent.
* Revise what is stored. Wouldn't it make sense to keep an exact copy of the executions?
* Async History
* Async History/log to big data stores (eg ES)?
* Different model for history? Runtime: all in one database. History: different databases for different tenants.

# BPMN

* Ad-hoc subprocess
* Event subprocess
* Non-interrupting
* Java-based gateway
* Message intermediate throw event + better pool support
* Event-based gateway parallel semantics
* Escalation

# Other

Listeners:
* Pre/post transaction commit
* Pre/post execution listener/behaviour/delegate
* Pre/post process first parse/ subsequent cache load



# Core engine really awesome stuff

* Allow for singletons (process engine scope - v5 semantics)/Stateful instances process definition scope / Stateful instances process instance scope
* Projections (column selects) for Query API
* Real concurrency for parallel constructs. Look at libs like Parseq.
* Different engines behind one API. Tenant based?
* Swap out behaviours, listeners, expressions at runtime
  * With specific conditions
  * Allow to patch in flight process instance by overriding behaviour



# Deprecation

* Remove old job executor?


# Docs

* Document RetryInterecptor
* Start with new guide. Core engine docs. Examples. Stories.

