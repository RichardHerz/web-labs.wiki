The file process_sim_params.js is specific to one lab. It defines the JS object simParams. Object simParams contains parameter values and methods which are common to all units in the simulation.

These parameters are used in all labs:

* labType, with options 'Dynamic' (default) or anything else not false. For non-dynamic labs, we are using 'Static'.

* simStepRepeats, the integer number of unit updates between display updates in object controller; set = 1 for the non-dynamic lab type, since controller.simTime, currently (July, 2020), is used for run count in non-dynamic labs.

* simTimeStep, the simulation time step value for a unit update; set = 1 for the non-dynamic lab type, since simTime currently (July, 2020) used for run count in that lab type. 

* WARNING: watch for numerical instabilities and oscillations with this Euler method of time stepping. If suspected, reduce simTimeStep until results do not change. Also see ability to adjust a process unit's internal unitStepRepeats for fast responding units.

* simTimeUnits, used by interfacer.copyData() for 'Dynamic' lab types to display in tables.

* updateDisplayTimingMs, the real time milliseconds between display updates for 'Dynamic' lab types.

__*For 'Dynamic' lab types*__

During one execution of method updateProcess in the controller object, method updateProcessUnits in the controller object may be executed one or more times, as specified by the value of simParams.simStepRepeats. For each execution of updateProcess, simulation time is updated by the product of simParams.simStepRepeats times simParams.simTimeStep.

Individual units may do one or more steps within one simulation update time step. Units whose properties change more rapidly than other units in the simulation may be specified to take multiple time steps within one simulation time step. See individual units for any unitStepRepeats value.

__*For non-dynamic lab types*__

With simStepRepeats and simTimeStep both set = 1, each click of the Run button will result interfacer.runThisLab() to call method controller.updateProcessUnits() one time, with controller.simTime being incremented by 1. Currently (July, 2020) controller.simTime is then used as the value of the number of runs (experiments) which have occurred between resets of the lab.