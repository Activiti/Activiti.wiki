# Document changes from v5

MANY changes. Most important ones:

* The whole execution tree structure has been revised
* Clean and simple to understand model
* Direct execution of BPMN Model, no transformation to different model
* Centralised agenda per service call, more correct BPMN execution
* Introduced CachedEntityManager, which looks in the cache and in the db. There is a parent class for all entity managers now. 
* Renamed runtimeService.signal to .trigger, to finally get rid of the confusion
* No more 'throws Exception'. All RuntimeExceptions.


# Tech debt

* Move to 4 spaces instead of 2
* Plenty of TODO's in the code. Revise and remove all of those.
* Check impact of LogMDC on engine execution


# Core engine

* Discuss:  getNumberOfActiveChildExecutionsForExecution in EndExecutionOperation. Do we need to put that in the db as a column (the is_boundary_event)
* Remove PVM and internal classes (ActivityImpl, ExecutionImpl, ActivityExecution)
* Use the UUID db generator by default
  * Do check the performance impact. Maybe there are alternatives (creating a pool of ids up front?)?
* Revise and discuss number of operations: is EndExecution/DestroyScope needed? Try to get to the minimal number of operations or split up in smaller ones?
* FlowNode behaviour: should it be an Object at parsing time? or should it be a runtime thing? Influences Parse Handler concept.
* Revise event dispatching
  * Now the if(isEventDispatchEndabled) is everywhere. Should become a oneliner.
  * Entity events should also be in peristence layer ... but not in the database layer?
* Discuss: expressions at parse time vs at runtime?
* Think about exposing command context and process engine config in ActivityBehavior instead of threadlocal
* Revise the CachedEntityManager approach. 
  * Should be done for ALL queries!
  * What about Query API that is used internally (probably should NOT be used)
  * What about Query API inside service task
* Revise methods om Process for searching elements. Always a for loop? Maybe put elements in a map for faster lookup?
* Revise TaskDefinitionParser and TaskDefinition concept. Is it still needed?
* Post deploy behaviour? Instead of big if-else (eg timer start). Should the behaviours have a post-deploy method?
* Should firing of ExecutionListeners be another Operation? Should we have more fine grained operations?
* Discuss: instance vs reuse for Java delegates
  * Or allow both, configurable in process definition
* Discuss: instance vs reuse for listeners. In v6 now is NEW instance!
* We need an easier way of adding executing listeners at runtime through parse handlers
* Disable events firing by default if it's on
  * Group events in groups to disable/enable groups easily
* Revise if Context.getExecutionContext() and related can be removed.
* Parallel GW -> locking which goes directly to db, such that a retry can be built in directly in the behaviour.




# Core Engine new features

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
*  Add helper method/class to select a certain sequence flow easily in a JavaDelegate (see ThrowsExceptionBehavior)
* Parallel join: default async true/exclusive true? With automatic retry (configurable # /  wait time)?
* Allow for way/hook point to queue non-transactional stuff until the transaction is comitted (eg email)



# Backwards Compatibility with v5

* Find a way to keep up to date with the engine changes, without having to copy/paste all the time
* Work out all the points where backwards compatibility is needed
* Think about/implement the  ways of backwards compatibility: always/existing/...
* Think about/implement how to run test suite in activiti 5 compatibility mode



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

* Bulk insert / delete for all entities (where it makes sense)
  * Special love for db's who don't support it
* IsDeleted() toevoegen op alle entities. Use it when trying to do a delete. Saves some processing power later on the way.
* Cleanup HistoryManager.recordActivityStart -> create a HistoricActivityInstanceEntity. Should be done in entityManager
* Too much delete methods (sometimes called remove/destroy/...). Consolidate!.
* Get all the persistence code behind interfaces. Nothing anymore in entities.
* Prototype a simple nosql impl
* Execute deletes and inserts in a fixed order (if possible): first entities of type A, then. Should avoid inserts without parent entity.
* Two layers for persistence -> 1) event throwing 2) actual persistence (to support other persisency techs)
* Discuss if we still want to offer  optimizeDeleteOperations in DbSqlSession ... wasn't a great sucess earlier but can't remember why.
* Avoid delete queries that do nothing
  * Keep track how many tasks/jobs/... exist for a given process instance. Will have impact on optimistic locking.


# Scripting

* Add Rhino integration. Stop depending on JDK javascript engine, too much troubles with that between JDK versions.


# Dynamic process definitions

* Dynamic task/subprocesses
* Dynamic creation of new process definition at runtime. Is it a new entry in the proc def table? Would be powerful.


# History

* Is ActivityInstanceEndHandler needed (and similar handlers)? Bake it in directly? Would probably be better.
* Store start time / end time on every historic element. Now it's mixed and not consequent.
* Revise what is stored. Wouldn't it make sense to keep an exact copy of the executions?
* Async History
* Async History/log to big data stores (eg ES)?
* Different model for history? Runtime: all in one database. History: different databases for different tenants.


# Forms

* The form properties should be deprecated (but still usable, remember backwards compatibility is king!), in favour of newer form approaches (based on json). This does mean we need a new UI to drive this all (coming from commercial?).
* Now -> often a task local variable is used. Think about having a runtime mapper that is resolved at runtime for variable transformation instead of copying it into a physical process variable.



# Core engine really awesome stuff

_but potentially hard to do_

* Projections (column selects) for Query API
* Real concurrency for parallel constructs. Look at libs like Parseq.
* Different engines behind one API. Tenant based?



# Deprecation

* Remove old job executor?


# Docs

* Document RetryInterecptor
* Start with new guide. Core engine docs. Examples. Stories.

------------------------------------------------------------------------------

## Core engine implementation

Let's take the simplest process definition: none start event -> none end event and assume the process definition has been successfully deployed before. 

The API and the services are compatibility with previous releases. So when calling a service method, eg RuntimeService.startProcessInstanceByKey(), this will - as before - go through a stack of 'wrappers' or Command Interceptors. These interceptors will be different for different environments and will take care of various things like starting a transaction before the logic and committing it afterwards. The logic itself is encapsulated in an implementation of the Command interface. One of CommandInterceptors will set up a CommandContext (this gives access to all internal classes and components and acts also as a 'bucket' of data during the lifetime of command execution) and an Agenda. 

Generally, a Command (and the various classes it calls) will fetch and manipulate database data (entities) while continuing the process by putting operations on the agenda. For example, the StartProcessInstanceCmd will fetch the BpmnModel from the cache, get the first FlowElement to execute andd create an execution representing the process instance, and then puts an operation on the agenda:

> commandContext.getAgenda().planContinueProcessOperation(execution);

The inner most CommandInterceptor (aptly named CommandInvoker) will execute the actual Command logic. Beyond that, it has a _runloop_ that simply keeps taking operations from the agenda until no more are found.

In the case of our simple example process definition, the _StartProcessInstanceCmd_ has created an execution to represent the ProcessInstance. It also has created an execution that is set to the first FlowElement (the none start event). The executions are basically used for two cases: to represent containers (eg process instance of embedded subprocess) and pointers to where the process instance is at. It is represented in the database as rows, with parent foreign keys, and thus forming an execution tree.

As shown above, the operation being put on the agenda is the 'ContinueProcessOperation'. These are currently the operations:

* ContinueProcessOperation: has a FlowElement. If the FlowElement is a sequence flow, it is followed. If it's a flow node (userTask, ServiceTask, etc), the ActivityBehaviour for that FlowNode (eg UserTaskActivityBehaviour) is fetched and execute. Most likely the behavior will put new operations on the agenda.
* TakeOutgoingSequenceFlowsOperation : as the name implies, takes the current FlowElement and leaves it through all the sequence flow going out of it
* TriggerExecutionOperation: takes the current FlowElement and fetches its ActivityBehavior. It then calls the trigger() operation (instead of the execute() method). Example: user task gets completed.
* EndExecutionOperation: Operation executed when an execution reaches a point where it can't continue anymore. Destroys the execution and propagates to all parent scopes and cleans up various stuff.
* DestroyScopeOperation: destroys a scope (embedded subprocess, task with a boundary, etc)
* ExecuteInactiveBehaviorsOperation: some FlowElements will implement the InactiveActivityBehavior interface, which is kind of 'background' behavior. Eg checking if conditions apply where the FlowElement might be continued.


## Design goals

The main design goals while refactoring the architecture of the core engine are:

* Backwards compatibility with Activiti 5. This is crucial and non-negotiable.
* Removal of the AtomicOperations and ExecutionImpl. They were from a time long ago and make understanding, extending and enhancing the engine more difficult than it should be.
* Use the BpmnModel as basis for execution vs internal model. Transformation always is more chance for errors, omissions or simply patterns that do not fit in the different model.
* Clean separation of EntityManagers, allowing a more flexibile persistence strategy
* Predictable structure of the the execution tree. In Activiti 5, a lot of optimizations went in for getting the execution tree as small as possible. The problem is that it is currently hard to understand the process instance state just looking at the tree. Secondly, a more predictable structure is important for dynamic process definitions/instances, adhoc tasks/subprocesses/... and upgradeability of process definitions.


Activiti v5 has shortcomings inherently to the decentralised agenda. Some things that work better:
* Tail recursion resolution: no more stackoverflow exceptions 
* Inclusive gw can now be implemented perfectly (see unit tests)
* Non-interruping behaviour is now better supported in exotic use cases

Activiti v5 has shortcomings inherently to the commands and entity managers layering. This now is solved by baking in cache lookup in the entity management logic.

