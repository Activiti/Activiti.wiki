Events are emitted by the process engine using a message queue so external components can react to them.
All these events implements the org.activiti.services.core.model.events.ProcessEngineEvent interface.

These events can be found in the activiti-services-events module. 

* ActivityStartedEvent
* ActivityCompletedEvent
* ProcessStartedEvent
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