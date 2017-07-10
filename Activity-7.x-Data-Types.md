## Process Engine
- Core Types
  - ProcessDefinition
    - id
    - name
    - version
    - deploymentId
  - ProcessInstance
    - id
    - businessKey
    - suspended
    - processDefinitionId
    - processDefinitionKey
  - Task
    - id
    - assignee
    - name
    - description
    - createTime
    - dueDate
    - priority
    - taskDefinitionKey
    - processDefinitionId
    - processInstanceId
  - ProcessInstanceVariables
    - processInstanceId
    - inputVariables


- Commands
  - StartProcessInfo
    - processDefinitionKey
    - variables
  - SignalProcessesInfo
    - name
    - inputVariables
  - ClaimTaskInfo
    - assignee
  - CompleteTaskInfo
    - inputVariables

- Events
  - ProcessEngineEvent (Parent)
    - 




