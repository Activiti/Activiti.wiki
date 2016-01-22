**Bugs**

https://github.com/Activiti/Activiti/issues/782

**Engine rewrite**

- Get rid of the ThreadLocal usage in Context
    - First tests seem to indicate for even a simple process definition (oneTask), up to 70 calls to Context.getContext() are made
    - Performance impact is minimal or zero
    - But the code will become way more cleaner and maintainable
    - This does mean the services will need to move to the Session layer again, instantiation when needed
    - Needs to be reviewed before final release, as it impacts interfaces such as ActivityBehavior and Entities
- Process - forum post https://forums.activiti.org/content/activiti-6-pluggable-persistence-feedback en https://forums.activiti.org/content/switching-persistence-layer + blog comment http://www.jorambarrez.be/blog/2015/09/17/pluggable-persistence-in-activiti-6/#comments
- Revise update + flush mechanism: now for a custom impl it's quite a bit of work. Review (and impl) if we could move this a layer higher.
- Review ExecutionTree class and its usage
- Rewrite history: no more listeners (like in v5, ActivityStart/EndHandler). Causes too much headaches.
- Make storing of start/end time on historic elements consistent
- All historic elements should have a userId column for keeping audit logs
- Store more information in the runtime tables
    - initiator on process instance, start times, etc.
    - task: claim time
    - On upgrade .. this does mean copying existing data to the runtime?
- Store assignee audit history
- Is EndExecution/DestroyScope needed? Can they be merged?
- Have a way to enable 'debug' mode that shows time spent in operations / database / #sql queries / ...

**New Features**

- Async history
    - Instead of x rows, store one row with all info that gets processed later
    - Easily portable to other async processing mechanisms (JMS, Redis, Hazelcast, etc)
    - Store more history? Execution tree for example
- Async event logging
    - Similar to async history
- Transient variables
- Expose transaction lifecycle hookpoints (commit/rollback/etc).
    - Use case: have a way to know a receive task is actually ready (and message back is not lost due to race conditions)
    - Should be in combination with a task that is used to send out a message
    - Allow to put 'logic' in this bucket (for example: sending of email is only done when transaction succeeded)
- Pre/post execution listener hookpoint
    - More hookpoints like that?
- Parallel gw: build in locking that goes directly to the database, such that a retry can be built into the behaviour
    - Should the parallel join be default async and exclusive?
- Multi instance variable mapper (might be a v5 thing too?)
- Dynamic tasks: add any task to the process instance on the root level
- Support for adhoc subprocess (BPMN)

**Performance**

- Split (but first measure, of course) ACT_RU_JOB into table for timer and aync jobs
    - Has been reported to do table scans on huge data sets
- Review bulk delete
    - Has been implemented, but led to deadlocks on MySQL.
    - Seems to be working fine on postgres
- Keeping flags to avoid extra deletes
    - Doesn't this lead to more concurrent updates of the process instance?
    - Or is there a way to do an append log that doesn't lead to optimistic locking in case of concurrency?
    - Discuss: getNumberOfActiveChildExecutionsForExecution in EndExecutionOperation. Do we need to put that in the db as a column (the is_boundary_event)
- Investigate execution tree fetching
    - instead of getting execution at a time, see what impact is of fetching the whole tree
    - probably needs to be configurable / process definition
- Investigate execution tree caching
    - In case of sticky sessions, it might make a lot of sense
    - How to validate a tree is still valid?
        - Execution id's should contain version/timestamp info?
- Compare and measure difference between v5 and v6 processes: measure and profile!

**Decisions**

- Should the old job executor be removed in v6?
    - Old jobexecutor -> in cluster spreads loads
    - New job executor -> lock time expired or empty (how about indices .... 2 queries instead of one)
    - Option to disable direct execution on async executor
- Same for Listeners (execution/task) / activity behaviours
    - All instantiated during parsing
    - Fix threading issue for classdelegate (line 142)
- Move to 4 spaces
    - We did it, but then went back due to merge conflicts between v5 commits and v6
    - Let's do it just before the final release
- Use UUID id generator by default (we know it's better for performance)
    - Feels like a good idea
    - Performance impact?
        - measure difference first
    - Generate UUID's before they are being used in a pool or some sort?

**Small Todo's**

- Simplify job acquire queries by moving suspension state to job
- IoSpecificaction/data objects has not yet been rewritten (still old way of parsing)
- Check deleteReason usage ánd provide interface with potential values
- Lookup of flow elements happens a lot: us a map instead of always iterating the elements
- Add convenience methods to easily add an execution listener/task listener during parsing (now: hassle with ActivitiListener)
- Firing of execution listeners code is duplicated, should be consolidated
- Now, the BpmnDeployer has a bit of 'special' logic dependening on the process definition. Review if this should be done by adding 'post deploy behaviour' to activityBehaviours
- What is the QueryVariables class doing? Can it be removed?
- Provide easier access to ExtensionElements (now it's quite low-level)
- Add a helper util method/class to easily select a sequence flow (in a behaviour) : see ThrowsExceptionBehavior
- Disable event firing by default.
    - Review if it's easy to enable/disable events right now
- Event dispatcher needs to become one-liner: now the if check is scattered everywhere
- Timer calculation with repeat is bit hard now. Switch to storing the previous executed date and calculate from there.
- VariableScopeImpl still needs some cleaning up
    - All entities should have a isDeleted(), can be used to save some processing power at the end
- Move unit testes to new AbstractActivitiTestCase
- verify database schema consistency
- Revise the many TODO's in the code. Ideally, all todo's are gone for the final.

**Compatibility**

- More upgrade/compatibility tests

**Documentation**

- Migration Guide
- Doc migration: setAssignee/setOwner/resolve/delegate methodsare gone in v6 for execution listener/script
    - They do not set correct history
- Terminate Multi Instance (6 only feature)
- New interfaces (entityManagers and such) need to be javadocced
- Json variable needs to be documented
- Rewrite user guide for v6.