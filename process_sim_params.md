The file process_sim_params.js is specific to one lab. It defines the JS object simParams. Object simParams contains parameter values and methods which are common to all units in the simulation.

Three parameters used in all labs are:
* labType, with options 'Single' (point), 'Profile' (data plot) and the default 'Dynamic'
* simStepRepeats, the integer number of unit updates between display updates in object controller
* simTimeStep, the simulation time step value for a unit update
* updateDisplayTimingMs, the real time milliseconds between display updates

During one execution of method updateProcess in the controller object, method updateProcessUnits in the controller object may be executed one or more times, as specified by the value of simParams.simStepRepeats. For each execution of updateProcess, simulation time is updated by the product of simParams.simStepRepeats times simParams.simTimeStep.

Individual units may do one or more steps within one simulation update time step. Units whose properties change more rapidly than other units in the simulation may be specified to take multiple time steps within one simulation time step. See individual units for any unitStepRepeats value.
