The objectives:

1. Show the added value of simulation for BPM,
1. Provide Getting started tutorial for `activiti-crystalball`.

# Table of Content
0. [The First Simulation Run.]

# The First Simulation Run.
## Objective
Execute your first simulation run.

## How to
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