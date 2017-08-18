Events are emitted by the process engine using a message queue so external components can react to them.
All these events implements the [org.activiti.services.core.model.events.ProcessEngineEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-api/src/main/java/org/activiti/services/api/events/ProcessEngineEvent.java) interface.

These events can be found in the [activiti-services-events](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/) module. 

* [ActivityStartedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/ActivityStartedEvent.java) 
* [ActivityCompletedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/ActivityCompletedEvent.java)
* [ProcessStartedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/ProcessStartedEvent.java)
* [ProcessCompletedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/ProcessCompletedEvent.java)
* [TaskCreatedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/TaskCreatedEvent.java)
* [TaskAssignedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/TaskAssignedEvent.java)
* [TaskCompletedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/TaskCompletedEvent.java)
* [VariableCreatedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/VariableCreatedEvent.java)
* [VariableUpdatedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/VariableUpdatedEvent.java)
* [VariableDeletedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/VariableDeletedEvent.java)
* [SequenceFlowTakenEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/SequenceFlowTakenEvent.java)

## Not covered
* ActivityCancelledEvent
* ActivityCompensateEvent
* ProcessCompletedErrorEvent