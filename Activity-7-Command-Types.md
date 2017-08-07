Commands are defined inside the *activiti-services-core-model* project
and they represent different actions that can be executed by the process engine and they will return a Command Result. When these commands are executed by the Message Endpoints the results will be sent to a different queue. 

- *Commands* (implements org.activiti.services.core.model.commands.Command)
  - StartProcessInstanceCmd
    - processDefinitionId
    - variables
  - SuspendProcessInstanceCmd
    - processDefinitionId
  - ActivateProcessInstanceCmd
    - processDefinitionId
  - SignalProcessInstancesCmd
    - name
    - inputVariables
  - ClaimTaskCmd
  - ReleaseTaskCmd
  - CompleteTaskCmd
    - inputVariables
- Command Results (implements org.activiti.services.core.model.commands.results.CommandResults)
  - StartProcessInstanceResults
    - processInstanceId
  - SuspendProcessInstanceResults
  - ActivateProcessInstanceResults
  - SignalProcessInstancesResults
  - ReleaseTaskResults
  - ClaimTaskResults
  - CompleteTaskResults