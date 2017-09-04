Get in touch if you want to participate and define the future of the Activiti project. 
For more information visit https://salaboy.com/2017/07/05/activiti-7-kick-off-roadmap/

Update #2 (September 2017): http://salaboy.com/2017/09/04/activity-7-roadmap-update-10917/
Update #1 (August 2017): https://salaboy.com/2017/08/01/activiti-7-roadmap-update-1817/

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
## Milestone #2 – September 2017 – In Progress
- Domain API + HAL API + Runtime Bundle
  - Integration Events & Cloud Connectors
- Release to Maven Central
- Distributed Notification Service (Design and Initial Implementation)
- Infrastructure Enabled Services
  - Tracer (Zipkin)
  - ELK Stack support (optional)
- Activiti Cloud Documentation
- Validation Examples
  - AWS
  - CloudFoundry
## Milestone #3 – October 2017

- Application Context Service – initial version
  - Provide basic case management constructs
  - Publish/Deploy Runtime Bundle Service
- Distributed Model Repository Service (Design and Initial Implementation)

## Milestone #4 – November 2017

- New Decision Runtime Design and Initial Implementation
- Process Engine Clean-ups and refactoring
  - BPMN2 Extensions
  - History Service
  - Job Executor
  - Timers
  - Emails Service
