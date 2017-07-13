## Process Engine
- Core Types
  - ProcessDefinition
    - id
    - name
    - version
    - description
    - (variableDefinitions)
    - resource links
      - start process
  - ProcessInstance
    - id
    - name
    - description
    - startDate
    - initiator
    - businessKey
    - status
    - processDefinitionId
    - resources links
      - processDefinition
      - tasks
      - variables
      - actions (suspend, resume, signal)

  - Task
    - id
    - assignee
    - owner
    - name
    - description
    - createdDate
    - claimedDate
    - dueDate
    - priority
    - processDefinitionId
    - processInstanceId
    - resources links
      - processInstance
      - variables
      - claim
      - release
      - complete 
  - ProcessInstanceVariables
    - processInstanceId
    - variables


- Commands
  - StartProcessCmd
    - processDefinitionId
    - variables
  - SignalProcessesCmd
    - name
    - inputVariables
  - CompleteTaskCmd
    - inputVariables

- Events
  - ProcessEngineEvent (Parent)
    - 




