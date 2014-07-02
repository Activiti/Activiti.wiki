The objectives:

1. Show the added value of simulation for BPM,
1. Provide Getting started tutorial for `activiti-crystalball`.

# Table of Content
0. Step 01 - Utils
 The First Simulation Run.
 Script handler how to.
0. Step 02 - Testing

# Step 01 - Utils
## The First Simulation Run.
### Objective
Execute your first simulation run.

### How to
2. Download clone [activiti](https://github.com/Activiti/Activiti) project from GitHub. `activiti-crystalball` is one of the activiti modules.
2. `activiti-crystalball` is standard [mvn](http://maven.apache.org/) project. Change dir to `modules/activiti-crystalball` and run `$mvn clean install`
2. What is behind? From the code perspective, let's have a look on the [TheFirstSimulationTest.java](https://github.com/Activiti/Activiti/blob/master/modules/activiti-crystalball/src/test/java/org/activiti/crystalball/examples/tutorial/step01/FirstSimulationRunTest.java) in the examples.

```
    public FirstSimulationRunTest() {
        super("org/activiti/crystalball/examples/tutorial/step01/FirstSimulationRunTest.cfg.xml");
    }

    @Deployment
    public void testSimulationRun() {
      runtimeService.startProcessInstanceByKey("basicSimulationRun");
      // all simulationManager executions are finished
      assertEquals(0, runtimeService.createExecutionQuery().count());
       // simulation run check (Simulation run has side effect. The counter value is increased)
      assertThat(Counter.value.get(), is(1l));
    }
```

3. [FirstSimulationRunTest.cfg.xml](https://github.com/Activiti/Activiti/blob/master/modules/activiti-crystalball/src/test/resources/org/activiti/crystalball/examples/tutorial/step01/FirstSimulationRunTest.cfg.xml) - There are 2 process engines used. The first one manages simulation experiment `simulationManager`. `simulation-run-activiti` is used inside simulationRun and executes simulation 
events.
3. [basicSimulationRun](https://github.com/Activiti/Activiti/blob/master/modules/activiti-crystalball/src/test/resources/org/activiti/crystalball/examples/tutorial/step01/FirstSimulationRunTest.testSimulationRun.bpmn20.xml) 
 is simple process with one service tasks which creates and executes simulation run.
3. [oneTaskProcess](https://github.com/Activiti/Activiti/blob/master/modules/activiti-crystalball/src/test/resources/org/activiti/crystalball/examples/tutorial/step01/FirstSimulationRunTest.oneTaskProcess.bpmn20.xml)
is deployed to the `simulation-run-activiti` engine (The first event in the event calendar). The second event start `oneTaskProcess`. `oneTaskProcess` increases `Counter` and ends.

## Script simulation event handler

# Step 02 - Testing

## bpmTest 
### Motivation
The most common tool for testing activiti processes is jUnit framework. The main issues with usage of jUnit tests for BPM processes are:
4. Time consuming - it takes a lot of time and effort to create jUnit test
4. Business user unfriendly - jUnit tests can be written only by developer with some knowledge of Java.
(When we want to make testing more attractive for business users, we have to provide tool in which it is easy to create test and evaluate results. On the other hand test has to be executed automatically.)
Testing framework for BPM platform should address two issues above. 
### How it could work:
5. User will do his normal job. Deploy processes, start process instances, complete user tasks.
5. Process engine will record all user events. (Event log is ready in 5.16-SNAPSHOT)
5. User will specify assertions. Assertions should be automatically evaluated (e.g. rule engine).
5. Crystalball can automatically replay events and evaluate assertions.

# Step 03 - Training

# Step 04 - Monitoring

# Step 05 - Reporting