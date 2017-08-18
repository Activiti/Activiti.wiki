Events are emitted by the process engine using a message queue so external components can react to them.
All these events implements the org.activiti.services.core.model.events.ProcessEngineEvent interface.

These events can be found in the activiti-services-events module. 

* [ActivityStartedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/ActivityStartedEvent.java) 
* [ActivityCompletedEvent] (https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/ActivityCompletedEvent.java)
* [ProcessStartedEvent](https://github.com/Activiti/Activiti/blob/master/activiti-services/activiti-services-events/src/main/java/org/activiti/services/events/ProcessStartedEvent.java)
* ProcessCompletedEvent
* TaskCreatedEvent
* TaskAssignedEvent
* TaskCompletedEvent
* VariableCreatedEvent
* VariableUpdatedEvent
* VariableDeletedEvent
* SequenceFlowTakenEvent

## Not covered
* ActivityCancelledEvent
* ActivityCompensateEvent
* ProcessCompletedErrorEvent