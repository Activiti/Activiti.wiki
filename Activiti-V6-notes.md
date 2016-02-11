## 6.0

- Port Jenkins jobs to v6 (JTA/None/Full/...)
- Review if async executor changes have been added to v5 embedded engine in v6
- Performance measurements vs v5
- Support for adhoc subprocess (BPMN)
- Split (but first measure, of course) ACT_RU_JOB into table for timer and aync jobs
    - Has been reported to do table scans on huge data sets
- Timer calculation with repeat is bit hard now. Switch to storing the previous executed date and calculate from there.
- ActivityBehaviour should get a reference to the commandContext passed. Using a new Interface that allows to set a CommandContext instance on the behaviour.
- Revise update + flush mechanism: now for a custom impl it's quite a bit of work. Review (and impl) if we could move this a layer higher.
- Make storing of start/end time on historic elements consistent. Best with a unit test that verifies timings by moving the clock significantly and checking the start-end times accordingly.
- Store more information in the runtime tables
    - initiator on process instance, start times, etc.
    - task: claim time
    - On upgrade .. this does mean copying existing data to the runtime?
- Add a new method that allows custom delegate logic to be executed after commit/command context close (eg sending an email, sending out a message ... only when commit has been successul). Attribute on servicetask/mail/execution listener/task listener... Important here is documentation with a custom receive behavior + messaging ...
- Review and fix DbSqlSession.optimizeDeleteOperations(). 
    - Measure performance impact for postgres for example (for executions only). Doesn't work for mysql.
    - Add layered delete if bulk delete doesn't seem to work.
- Remove the old job executor + document migration changes.
- Execution/Listeners should be instantiated at runtime. Review if this is happening everywhere.
- Move to 4 spaces
    - We did it, but then went back due to merge conflicts between v5 commits and v6
    - Let's do it just before the final release
- IoSpecificaction/data objects has not yet been rewritten (still old way of parsing)
- Check deleteReason usage ánd provide interface with potential values
- Disable event firing by default. Enabled it when a listener gets registered
- Event listener if-enabled check needs to be applied everywhere
- Process definition suspension not working when running on multiple nodes. Enough to cache the BPMN model and not the entity?
- More upgrade/compatibility tests

## Post 6.0

- Store assignee audit history
- Transient variables
- Async history
    - Instead of x rows, store one row with all info that gets processed later
    - Easily portable to other async processing mechanisms (JMS, Redis, Hazelcast, etc)
- Async event logging (if async history is proven to be better performing)
    - Similar to async history
- Multi instance variable mapper (might be a v5 thing too?)
- Dynamic tasks: add any task to the process instance on the root level
- Simplify job acquire queries by moving suspension state to job
- Add convenience methods to easily add an execution listener/task listener during parsing (now: hassle with ActivitiListener)
- Firing of execution listeners code is duplicated, should be consolidated
- Provide easier access to ExtensionElements (now it's quite low-level)


**Documentation**

- Migration Guide
    - ActivityBehaviour package is changed 
    - CommandContextCloseListener interface change
    - Context.getCommandContext.getTransactionContext -> now on Context
- Doc migration: setAssignee/setOwner/resolve/delegate methods are gone in v6 for execution listener/script
    - They do not set correct history
- Terminate Multi Instance (6 only feature)
- New interfaces (entityManagers and such) need to be javadocced
- Json variable needs to be documented
- EngineServices are removed. Should use ProcessEngineConfiguration.getRuntimeService for example.
- Rewrite user guide for v6.