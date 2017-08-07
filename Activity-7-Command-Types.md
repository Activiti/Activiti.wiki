Commands are defined inside the *activiti-services-core-model* project
and they represent different actions that can be executed by the process engine and they will return a Command Result. When these commands are executed by the Message Endpoints the results will be sent to a different queue. 

- Commands (org.activiti.services.core.model.commands)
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
- Command Results (org.activiti.services.core.model.commands.results)
  - StartProcessInstanceResults
    - processInstanceId
  - SuspendProcessInstanceResults
  - ActivateProcessInstanceResults
  - SignalProcessInstancesResults
  - ReleaseTaskResults
  - ClaimTaskResults
  - CompleteTaskResults