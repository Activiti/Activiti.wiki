# THIS PAGE IS OBSOLETE - for up to date information, please refer to [Activiti Milestones](https://github.com/activiti/activiti/milestones) and [Activiti Developers Guide](https://activiti.gitbooks.io/activiti-7-developers-guide/content/getting-started.html) and [Alfresco Nexus](https://artifacts.alfresco.com/nexus/) for milestone artifacts

Get in touch if you want to participate and define the future of the Activiti project. 
For more information visit our [Original Roadmap](https://salaboy.com/2017/07/05/activiti-7-kick-off-roadmap/) and the following updates. We are currently working on what is described in this page. 

# Activiti Cloud 7.1.x Release Train (Updated May '19)

For 7.1.0 we are focused on adding more support for BPMN elements and maturing each component to provide more features. We want to make sure that people creating applications with Activiti Cloud can test these applications in distributed environments in an intuitive way, as well as troubleshoot when things go wrong. For this reason we are putting a lot of effort in CI/CD integrations and we keep delivering fixed versions every time that a change happens in our services.

Here are the main milestones as is organised in GitHub issues (subject to change as we make progress): 
- [7.1.0.M1](https://github.com/Activiti/Activiti/milestone/12) - Released
  - HELM Chart improvements and hardening
  - Updated Getting Started Guides and Quickstarts for Jenkins X
  - Swagger File generation per starter at compilation time \(validated service clients\)
  - Modeling App:
    - Improved Import/Export from Modeling app
    - Improved model validations
  - BPMN Process Models are now available from Query Service
  - Improved Process Extensions mechanism
  - Process Instance Id is now linked with Task information in Query Service
  - Cloud Native BPMN Signal Events Support 
    - Intermediate Catch/Throw
      - Start Event
      - Boundary Event
  - Support for Query and Audit event handlers
  - Improved REST Error Handlers for all services, now handled at service-common level
- [7.1.0.M2](https://github.com/Activiti/Activiti/milestone/19) 
  - [Core] Testing Step Library for making sure that our test scenarios can grow
    - Streamline scenario testing
    - Core Steps
      - Start Event, Sequence Flow, Service Task (IntegrationRequest), User Task ()
      - Operations 
  - [Infrastructure] Remove duplication from internal and external HELM Charts
  - [Infrastructure] Rename of the services
  - [BPMN] SubProcess embedded support
    - Test/Conformance
    - Add Modeling Elements
  - [BPMN] Signals (Signals second phase) / acceptance tests depending on the testing step lib
  - [DevOps] Improve release process, remove pain points in Bamboo
  - [DevOps] Add Modeling with e2e to community Pipelines, improve release process
- [7.1.0.M3](https://github.com/Activiti/Activiti/milestone/21)
  - [Core] Versioning work for deployments 1st Iteration (Release & Deployment Activiti Cloud Concept) 
  - [Core] Application Service/Operator upgrade to use CRDs and routing
    - Add to HELM charts  and examples
  - [BPMN] Inclusive Gateway
    - Test/Conformance
    - Add Modeling Elements
  - [BPMN] Error/Terminate/End Events
    - Test/Conformance
    - Add Modeling Elements
  - [Infrastructure] Swagger aggregation at Gateway/Application Operator level
  - [Infrastructure] Use Version Streams
  - [Infrastructure] Tracing/Monitoring helm charts with Zipkin and open tracing
  - [Applications/User Interface] ADF demos in community repos
  - [Applications/User Interface] Add Variable Mappings Screens to Community
- [7.1.0.Beta1](https://github.com/Activiti/Activiti/milestone/23)
  - [BPMN / Core] Exception Handlers, mechanism for connectors and business exceptions
    - New Service here, add to HELM Charts and Examples + Acc Tests
  - [BPMN/ Core] Business Rule Task / Decision Runtime
    - Test/Conformance
    - Add Modeling Elements
    - Editors??
  - [Applications / User Interfaces] Modeling services improvements for persistence and pipelines
  - [Infrastructure] Database Scripts/Flyway solution 1st phase
    - Database Schema per Service (Runtime Bundle per Schema)
- [7.1.0.Beta2](https://github.com/Activiti/Activiti/milestone/24)
  - [Core] Notification Service review and second phase
  - [BPMN / Core] Timers initial iteration
    - Test/Conformance
    - Add Modeling Elements
  - [API] Data migration / clean up / admin endpoints ??
  - [BPMN] User Task Idenpendent Runtime (1st phase) ??
  - [Infrastructure] Istio deployments and policies ??
  - [Infrastructure] Database Scripts/Flyway solution 2nd phase
    - Database Schema per Service (Runtime Bundle per Schema)
- [7.1.0.RC1](https://github.com/Activiti/Activiti/milestone/25)
  - [BPMN Timers / Core] second iteration
  - [BPMN / Core ] Messages initial iteration
  - [Examples & Docs] add examples with new BPMN Constructs
    - Reduce the amount of steps required to build an application
    - Improve usability
- [7.1.0.RC2](https://github.com/Activiti/Activiti/milestone/26)
  - Hardening, no new features
  - [Examples & Docs] add examples with new BPMN Constructs
    - Reduce the amount of steps required to build an application
    - Improve usability
- [7.1.0.GA](https://github.com/Activiti/Activiti/milestone/27)
  - Hardening, no new features
  - [Examples & Docs] add examples with new BPMN Constructs
    - Reduce the amount of steps required to build an application
    - Improve usability


## Next -  2020 / Activiti Cloud 8.x
- Collaboration Services
- BluePrint for HealthCare, Finance, Games
- AI bindings and abstractions

# 7.0.x Release Train

[You can also check our overall project board here](https://github.com/Activiti/Activiti/projects/1)
- [Update #13 (Jan 2019)](https://salaboy.com/2019/01/30/activiti-cloud-rc1-released/)
- [Update #12 (Dec 2018)](https://salaboy.com/2019/01/07/activiti-core-activiti-cloud-beta5-released/)
- [Update #11 (Dec 2018)](https://salaboy.com/2018/12/12/activiti-core-activiti-cloud-beta4-released/)
- [Update #10 (Nov 2018)](https://salaboy.com/2018/11/13/activiti-core-activiti-cloud-beta3-are-out/)
- [Update #9 (Aug 2018)](http://salaboy.com/2018/08/29/activiti-activiti-cloud-roadmap-update-29-08-18/)
- [Update #8 (May 2018)](http://salaboy.com/2018/05/03/4280)
- [Update #7 (March 2018)](salaboy.com/2018/03/22/activiti-activiti-cloud-roadmap-update-22-3-18/)
- [Update #6 (January 2018)](https://salaboy.com/2018/02/05/activiti-activiti-cloud-roadmap-update-5-2-18/)
- [Update #5 (December 2017)](https://salaboy.com/2017/12/04/activiti-activiti-cloud-roadmap-update-4-12-17/)
- [Update #4 (November 2017)](https://salaboy.com/2017/11/06/activiti-activiti-cloud-roadmap-update-61117/)
- [Update #3 (October 2017)](https://salaboy.com/2017/10/02/activiti-7-roadmap-update-31017/)
- [Update #2 (September 2017)](https://salaboy.com/2017/09/04/activity-7-roadmap-update-10917/)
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

## [Milestone #2](https://github.com/Activiti/Activiti/milestone/3) – [September 2017](https://salaboy.com/2017/09/29/activiti-activiti-cloud-7-ea201709-are-out/) – Ended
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

## [Milestone #3](https://github.com/Activiti/Activiti/milestone/4) – [October 2017](https://salaboy.com/2017/11/03/activiti-activiti-cloud-7-ea201710-are-out/) - Ended
- Refactor Activiti Cloud Services
- Process Def & Instance Security model
- Activiti Cloud Connectors
  - Process Engine refactoring to avoid JavaDelegates and classpath extensions
  - Kubernetes Service ready
- Model Repository Service (Design and Initial Implementation)
- Form Service (Initial discussions and planning)

## [Milestone #4](https://github.com/Activiti/Activiti/milestone/5) - [November 2017](https://salaboy.com/2017/12/04/activiti-activiti-cloud-7-201711-ea-are-out/) - Ended
- Runtime Bundle & Services Hardening
	- Process Def & Instance Security Policies model
- Tracing & Monitoring integrations common to all our services
- Activiti Cloud Connectors Examples
- JHipster Integration and Examples
- Process Model Service - Initial Draft
- Kubernetes & AWS deployments improvements

## [Milestone #5](https://github.com/Activiti/Activiti/milestone/6) - [December 2017](https://community.alfresco.com/community/bpm/blog/2018/01/09/activiti-activiti-cloud-7-201712-ea-are-out) - Ended
- Extended Tests for distributed deployments to a live environment (24/7)
- Process Model Service - Initial Implementation to release
- Project & Groups Service - Initial Implementation to release
- Elastic Search Query Service - Initial implementation to release
- Notification Service PoC 
- Distributed Logging, Monitoring and Tracing
  - ELK Stack (or similar)
- Process Runtime & Connectors Registry
- Automated Release Tests - Initial approach

## [Milestone #6](https://github.com/Activiti/Activiti/milestone/7) - [January 2018](https://salaboy.com/2018/02/05/activiti-activiti-cloud-roadmap-update-5-2-18/) - Ended 
- Process Runtime Service APIs (review and proposal)
- Notification Service initial implementation for release
  - Query Module now use GraphQL to provide faster and better options for data retrieval
- Improved Activiti Cloud Connectors Starter
  - Connectors now use dynamic binding to improve traceability
- Kubernetes ConfigMaps Research
- Improved Deployment Descriptors for Kubernetes
  - Tests in AWS environments using our Helm Charts
  - Tests in PKS Pivotal Early Access Environment
  - Shared Helm Charts with the Alfresco Platform Services for core infrastructure


## [Milestone #7](https://github.com/Activiti/Activiti/milestone/8) - [February/March/April 2018](salaboy.com/2018/03/22/activiti-activiti-cloud-roadmap-update-22-3-18/) - Ended - 
- Digital Business Platform API Alignment (new module introduced) 
- Process Modelling Services next iteration
  - Process Modelling Validation Endpoint for BPMN models
- Process Definition based security alignment in Runtime Bundle and Query
- Kubernetes Service Registry, Kubernetes Discovery Client and ConfigMaps
- Large POM refactorings required to improve project maintenance and dependency management
- Activiti Scripts for speeding up the release process
- Cloud Native BPMN Signal and Message Behaviours (initial draft/still under develop)
- Web Socket for GraphQL subscriptions and integration with Gateway and Keycloak (still under develop)
- Hardened our Acceptance Tests for Runtime and Modeling Services
- Introduced a draft for our Performance Tests suite
- Introduced Angular/ADF Demo UI Draft

## [Beta1](https://github.com/Activiti/Activiti/milestone/9) - [Aug 2018](http://salaboy.com/2018/08/29/activiti-activiti-cloud-roadmap-update-29-08-18/) - Done
- Process Definition based security unification
- Cloud Native BPMN Signal and Message Behaviours
- New Process & Task Runtime Java APIs + 
- Application Service
- Refinements and consistency improvements
- BluePrint repository split improvements to use query & audit
- Notifications PoC with GraphQL integration at the gateway layer
- Jenkins X (jenkinsx.io) support and alignment
- HELM Charts for Infra & Applications
- Spring Cloud Kubernetes upgrade and improvements

## [Beta2](https://github.com/Activiti/Activiti/milestone/10) - [Sept 2018]() - Done
- CI/CD using Jenkins X 
- Spring Community Articles
- BPMN timers & Spring Cloud Kubernetes Distributed Timers
- Improved Modeling Services Backend
- Connectors RFC
- Application Structure RFC
- Acceptance Tests Hardening

## [Beta3](https://github.com/Activiti/Activiti/milestone/15?closed=1) - [Nov 2018](https://salaboy.com/2018/11/13/activiti-core-activiti-cloud-beta3-are-out/) - Ended - 

## [Beta4](https://github.com/Activiti/Activiti/milestone/16?closed=1) - [Dec 2018](https://salaboy.com/2018/12/12/activiti-core-activiti-cloud-beta4-released/) - Ended - 

## [Beta5](https://github.com/Activiti/Activiti/milestone/17?closed=1) - [Dec 2018](https://salaboy.com/2019/01/07/activiti-core-activiti-cloud-beta5-released/) - Ended

## [RC1](https://github.com/Activiti/Activiti/milestone/11?closed=1) - [Jan 2019](https://salaboy.com/2019/01/30/activiti-cloud-rc1-released/) - Ended

## [Activiti Cloud 7.0.x GA]() - [Feb 2019]()
