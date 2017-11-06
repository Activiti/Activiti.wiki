Get in touch if you want to participate and define the future of the Activiti project. 
For more information visit our [Original Roadmap](https://salaboy.com/2017/07/05/activiti-7-kick-off-roadmap/) and the following updates. We are currently working on what is described in this page. 
[You can also check our overall project board here](https://github.com/Activiti/Activiti/projects/1)

- [Update #4 (November 2017)](https://salaboy.com/2017/11/06/activiti-activiti-cloud-roadmap-update-61117/)
- [Update #3 (October 2017)](https://salaboy.com/2017/10/02/activiti-7-roadmap-update-31017/)
- [Update #2 (September 2017)](http://salaboy.com/2017/09/04/activity-7-roadmap-update-10917/)
- [Update #1 (August 2017)](https://salaboy.com/2017/08/01/activiti-7-roadmap-update-1817/)

## Milestone #0 – July 2017 – Ended
- Clean up Activiti
- Domain API + HAL API + Runtime Bundle
   - process definitions
   - process instances
   - tasks
   - XML/JSON/SVG for process definitions
- Audit Service: Event Store for Audit Information
- Identity Management and SSO (KeyCloak implementation)
- First Release Process

## Milestone #1 – August 2017 – Ended
- Domain API + HAL API + Runtime Bundle
  - Improvements, refinements and additions
- Query Service: Event Store for Runtime Information
  - Security Enabled
  - JPA – Reference Implementation
- Infrastructure Enabled Services
  - Gateway (Zuul)
  - Application Registry (Eureka)
  - SSO & IDM (Keycloak default implementation)
  - All Services are Docker Enabled
  - All Services can be deployed into Kubernetes
- Cloud Examples

## Milestone #2 – September 2017 – Ended
- Domain API + HAL API + Runtime Bundle
- Audit Service Mongo DB alternative
- GraphQL review in progress
- Release to Maven Central
- Infrastructure Enabled Services
  - Helm Charts
  - Cloud Documentation
  - Cloud Examples Improvements
- Validation Examples
  - AWS
  - Kubernetes / Minikube
  - Docker Compose

## Milestone #3 – October 2017 - Ended
- Refactor Activiti Cloud Services
- Process Def & Instance Security model
- Activiti Cloud Connectors
  - Process Engine refactoring to avoid JavaDelegates and classpath extensions
  - Kubernetes Service ready
- Model Repository Service (Design and Initial Implementation)
- Form Service (Initial discussions and planning)

## Milestone #4 - November 2017 - In Progress -
- *Runtime Bundle & Services Hardening*
	- *Process Def & Instance Security model*
	- *Contracts and Rest Docs*
	- *Feign Clients Examples and tutorials*
	- *Tracing Integration*
- *Activiti Cloud Connectors Examples*
- *JHipster Integration and Examples*
- *Application Context Service* - (Design and Initial Implementation)
	- Publish/Deploy/Group Runtime Bundle Service
	- Case Management Constructs (Design and PoC)
- *Notification Service* - Initial Implementation
- *Process Model Service* - Initial Implementation
- *Form Runtime Service + Cloud Starter*
- *Kubernetes & AWS deployments improvements*

## Milestone #5 - December 2017
- *Application Context Service* 
	- Case Management Scenarios 
- *Form Model Service* - Initial Implementation
- *Decision Model Service* - Initial Implementation
- *New Decision Runtime* (Design and Initial Implementation)
- *Back to Basics Examples*

## Milestone #6 - January 2018
 - *Polyglot MicroProcessEngine PoC*
 - *Deployment Service & Pipeline* (Design and initial implementation)
 - *Process Engine Clean ups and refactoring*
	- BPMN2 Extensions
	- History Service
	- Job Executor
	- Timers
	- Emails Service