We should make it easier to configure the Activiti Engine e.g. don't require to configure the Engine via XML and property files. In addition, it should be easy to switch from the default in-memory database in the Activiti Explorer to another database and create the schema automatically.

We should read a db.properties file in the home folder of the user (by default) and if it's there we should read the Activiti Engine configuration from a, to be created, database table. If the db.properties file is not there or the connection to the database fails the current XML configuration is read.
This gives the flexibility to administer the process engine configuration from the Activiti Explorer and make it available to a cluster of Activiti Engines. 

To make it possible to switch to another database we should implement an interceptor in the command context object to prevent new process instances to be started and task be completed etc. Running jobs should be completed before you can switch to another database.

List of available configuration options:

- History level
- Job executor configuration
- Define job prioritization (process definition jobs, specific activity jobs)
- Mail server configuration