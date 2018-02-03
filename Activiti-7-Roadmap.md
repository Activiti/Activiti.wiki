Get in touch if you want to participate and define the future of the Activiti project. 
For more information visit our [Original Roadmap](https://salaboy.com/2017/07/05/activiti-7-kick-off-roadmap/) and the following updates. We are currently working on what is described in this page. 
We also recommend you to check our GitBook for [Activiti & Activiti Cloud](https://activiti.gitbooks.io/activiti-7-developers-guide/content/getting-started.html)

[You can also check our overall project board here](https://github.com/Activiti/Activiti/projects/1)
- [Update #6 (January 2018)](salaboy.com/)
- [Update #5 (December 2017)](salaboy.com/2017/12/04/activiti-activiti-cloud-roadmap-update-4-12-17/)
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

## Milestone #2 – [September 2017 – Ended](https://salaboy.com/2017/09/29/activiti-activiti-cloud-7-ea201709-are-out/)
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

## Milestone #3 – [October 2017 - Ended](https://salaboy.com/2017/11/03/activiti-activiti-cloud-7-ea201710-are-out/)
- Refactor Activiti Cloud Services
- Process Def & Instance Security model
- Activiti Cloud Connectors
  - Process Engine refactoring to avoid JavaDelegates and classpath extensions
  - Kubernetes Service ready
- Model Repository Service (Design and Initial Implementation)
- Form Service (Initial discussions and planning)

## Milestone #4 - [November 2017 - Ended](https://salaboy.com/2017/12/04/activiti-activiti-cloud-7-201711-ea-are-out/)
- Runtime Bundle & Services Hardening
	- Process Def & Instance Security Policies model
- Tracing & Monitoring integrations common to all our services
- Activiti Cloud Connectors Examples
- JHipster Integration and Examples
- Process Model Service - Initial Draft
- Kubernetes & AWS deployments improvements

## [Milestone #6](https://github.com/Activiti/Activiti/milestone/6) - December 2017 - Ended
- Extended Tests for distributed deployments to a live environment (24/7)
- Process Model Service - Initial Implementation to release
- Project & Groups Service - Initial Implementation to release
- Elastic Search Query Service - Initial implementation to release
- Notification Service PoC 
- Distributed Logging, Monitoring and Tracing
  - ELK Stack (or similar)
- Process Runtime & Connectors Registry
- Automated Release Tests - Initial approach

## [Milestone #6](https://github.com/Activiti/Activiti/milestone/7) - January 2018 - Ended - 
- Process Runtime Service APIs (review and refactoring)
- Notification Service initial implementation for release
- Improved Activiti Cloud Connectors Starter
- Kubernetes ConfigMaps Research


## Milestone #7 - February 2018 - In Progress - 
- Process Runtime APIs (Definition & Refactoring)
  - Process Engine Clean ups and refactoring
    - BPMN2 Extensions
    - History Service
    - Job Executor
    - Timers
    - Emails Service
- Application Service + Application Runtime
- Itsio.io Research and initial integration
- New Application Gateway (support Eureka, Spring Cloud, WebSockets)
- Kubernetes Service Registry and Service Brokers review
- Security & SSO review (review Apache Shiro Wildcard Permission)

## Milestone #8 - March 2018
- Application Service (Add Case Management Constructs)
- Deployment Service & Pipeline (Design and initial implementation)
- JHipster Microservices Infrastructure Integration

**Note: Activiti & Activiti Cloud Beta Release Prep Work**

## Milestone #9 - April 2018
- Decision Service initial draft implementation
- Polyglot MicroProcessEngine PoC