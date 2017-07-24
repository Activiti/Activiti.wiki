## Activiti Services Data Types
- Core Types (org.activiti.services.core.model)
  - ProcessDefinition
    - id
    - name
    - description
    - version
  - ProcessInstance
    - id
    - name
    - description
    - processDefinitionId
    - initiator
    - startDate
    - businessKey
    - status
  - Task
    - id
    - owner
    - assignee
    - name
    - description
    - createdDate
    - claimedDate
    - dueDate
    - priority
    - processDefinitionId
    - processInstanceId
    - parentTaskId
    - status
  - ProcessInstanceVariables
    - processInstanceId
    - variables (Map)

- Commands
  - StartProcessInstanceCmd
    - processDefinitionId
    - variables
  - SignalProcessInstancesCmd
    - name
    - inputVariables
  - CompleteTaskCmd
    - inputVariables

- Events
  - ProcessEngineEvent (Parent)
    - 



