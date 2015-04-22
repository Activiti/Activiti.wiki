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

## Backwards compatibility

A copy of the activiti v5 engine was made in a module activiti5-compatibility (AND package was changed to org.activiti5). When this jar is on the classpath, a check will be done and effectively a new ProcessEngine based on the same config will be created, handling all entry points (process start, task complete) for data that is tagged as v5 data. This 'tag' happens during the execution of the upgrade script.



## TODO's

* **Bring the branch up to date with the current master. This will not be easy due to package changes. Maybe create a big patch file and then change the package names everywhere?**
* Remove PVM and internal model classes (ExecutionImpl, ActivityImpl) AFTER unit tests run.
* Revise and discuss number of operations: is EndExecution/DestroyScope needed? Try to get to the minimal number of operations.
* SkipExpressions on sequenceflow (used to be on TransitionImpl). Probably need to be handled at runtime
* condition expression at runtime
* execution listeners on sequence flow
* CdiEventSupportBpmnParseHandler : Commented out the bit with the transitionImpl. Must be revised.
* revise methods om Process for searching elements. A bit unwieldy at the moment
* revise ActivityExecution methods after more cleanup
* Commented out quite a bit of cases in the StartEventParseHandler
* Commented out quite a bit in BpmnActivityBehavior. Revise.
* getCurrentFlowElement of ExecutionEntity needs to take in account when the proc def is not in the cache (or the cache must get smarter)
* Implement process definition cache lookup correctly
* StartProcessInstanceCmd: initiator from variable
* Disabled StartEventHistoryParseHandler for now
* Commented out quite a bit in DefaultHistoryManager and FlowNodeHistoryParseHandler
* Commented EndEventParseHandler. Needs more love
* Commented quite a bit of UserTaskParseHandler
* Added TaskDefinitionParser to extract task definition logic from UserTaskParseHandler. But needs more copy pasting from bitbucket code. Problem is, TaskFormHandler has diverted a lot since then.
* UserTaskHistoryParseHandler commented
* TaskCompleteCmd commented out fireEvent and involvedUser
* AbstractBpmnActivityBehavior commented out the hasCompensationHandler
* commented out deleteHistoricProcessInstanceById in HistoricProcessInstanceEntityManager (otherwise deleteDeployment did not work).
* serviceTaskParseHandler. Commented out setFailedJobRetryTimeCycleValue (no idea what the purpose is)
* TimerEventDefinitionParseHandler: commented out everything but the timers
* StartProcessInstanceByMessageCmd: use of cache could be better
* Move all unit tests to AbstractActivitiTestCase
* Further work out backwards compatibility
* Post deploy behaviour? Instead of big if-else (eg timer start)
* Revise event dispatching for enitities. Should all be in insert/delete
* Variable scopes: think about local, but also scoped (subprocess, callactivity)
* Variables multi instance: mapping? Create a transformation handler that is called automatically at end
* Transient variables 
* Think about exposing command context in ActivityBehavior instead of threadlocal
* Remove old job executor?
* Discuss: expressions at parse time? At runtime
* TerminateEndEventActivityBehavior: deleteDataRelatedToExecution duplicated. Needs to be solved
* JOB_EXECUTION_SUCCESS/FAILURE has been removed (did not fit operation with agenda approach). Fix.

## Internal chaanges

* Introduced CachedEntityManager, which looks in the cache and in the db. There is a parent class for all entity managers now
* Renamed runtimeService.signal to .trigger, to finally get rid of the confusion
* Refactored Boundary Event Timer, really hacky solution with activityId is now gone. Added TriggerTimerEventJobHandler to processEngineConfiguration
* Introduced InactiveActivityBehaviour (inclusive gw use case triggered it) for backgroup activity behaviors.

## Ideas (yet to discuss further and prototype)

### Flownode behaviour

The flownode now has an untyped _behavior_ member, which is the ActivityBehaviour executed at runtime. This should be revised, as it's not clean that the model has execution logic in it. Runtime lookup of the ActivityBehaviour should be tested on performance impact. At the same time, it opens up a lot of cool things like runtime modification of behaviour in specific cases, monkey patching, etc.

### Centralize event dispatching. 

Now the event throwing is spread accross classes.

### Async history. 

By default relational db, but certainly look into Elastic Search and others.

# Avoid delete queries

Keep track of how many tasks, jobs, etc are created for a given process instance. Think about what this means for optimistic locking.

### Start times

Many entities (eg process instance) don't have timing information. They are stored on the historical counterparts. However, not everyone uses history. We should look into what data we can duplicate from history that would make sense on the runtime entities.

### Agenda debug

Have a way to enable 'debug' mode that displays agenda operations, timings, and sql queries. Ideally a report on how much % of time is spent in logic vs % in db.

### Fetch more data 

(eg execution tree) with timestamp based caching to avoid new queries. Or use process engine UUID/names to check who last accessed and see if cache is still valid. This has impact on optimistic locking (needs discussion and thought)

### System variables

Currently, there are only process variables, scoped globally or local. Maybe we need a new kind: system variables, which don't show up in regular queries but can be used for technical solution (many solutions out in the wild depend on variables to get stuff done).

### Data

Bpmn 2.0 isn't great on the data front, it leaves a lot open to interpretation. We should offer a consistent data story. Once the data story is clear, connectors and service calls, modeling tools gets way easier in usage.

### Custom extension elements

With the BpmnModel being more prominent available everywhere, it should be easier to retrieve custom extension elements. People should be able to easily add custom extension elements and retrieve them. Maybe even provide some typing for it?

### Real concurrency

Asked since day 1: real concurrency. Which we've never looked into due to transaction problems and synchronization. Let's rediscuss if this still holds today. Look into lightweight solutions like Parseq (https://github.com/linkedin/parseq).

### Forms

The form properties should be deprecated (but still usable, remember backwards compatibility is king!), in favour of newer form approaches (based on json). This does mean we need a new UI to drive this all (coming from commercial?).

### Runtime form variable mapping

Now -> often a task local variable is used. Think about having a runtime mapper that is resolved at runtime for variable transformation instead of copying.

### Easier process testing and the chaos monkey

Currently, writing a unit test involves creating a process, putting it in the right place and running a certain path in the process. A very good addition would be to have a 'meta-notation' (maybe based on annotations) for describing an expected path (similar to bringing the process instance to a certain place in the process).This way, more complex processes can just be created in the modeler, dropped in a unit test and described what is expected.

This leads to the next point: the chaos monkey. Who tries to find himself a way to the end of the process instance. Maybe the chaos monkey needs to be a unit test code generator, maybe not. 

# Native json support