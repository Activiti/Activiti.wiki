Activiti

- [DONE] Switch to SLF4j (5.12) - 1 day of work (Frederik)
- JIRA cleanup (5.12) - 2 days of work (Frederik)
- jdk 7 test suite on QA + fix unit tests that fail now and then (5.12) (2 days of work) (Frederik)
- Reporting (BIRT --> 1 of 2 reports in Explorer) (5.12) (1 week) (Frederik)


- Implement Activiti upgrade script (5.12) --> 1 week of work (Joram)
- Pools and lanes and message flows (5.12) --> message flow and correlation definition on collaboration level. Message flow has a relationship to the correlation definition. In addition the message flow has an input definition to define the message payload. (2 weeks of work) (Joram)


- Camel messaging (5.12) --> Implement a CamelBehavior class in which you can inject a routebuilder in the camel context, and implement Cache on engine level for routebuilders. Check if routebuilder already is injected. (1 week of work) (Tijs)
- BPMN parser + (fluent api) + BPMN DI generatie (1 week of work) (Tijs)
- Activiti Designer improvements (5.12) (2 weeks of work) (Tijs)

-------------------------------------------------------------------------------------

- edge cases for database queries on data in cache (5.12) (2 days) (Joram)
- [DONE] deployment cache --> fix deployer cache relationship, limit for number of definitions in cache, create interface on deployment cache (5.12 lower priority)
- Cleanup code (e.g. event mechanism in Explorer) (5.12) (2 days)

- history asynchronous (5.13)
- Task store + create cmis tasks etc (5.13)
- process migration (5.13)