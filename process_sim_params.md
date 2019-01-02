The file process_sim_params.js is specific to one lab. It defines the JS object simParams. Object simParams contains parameter values and methods which are common to all units in the simulation. 

The three parameters used in all labs are:
* simStepRepeats, the integer number of unit updates between display updates in object controller
* simTimeStep, the simulation time step value of the main repeat in object controller
* updateDisplayTimingMs, the real time milliseconds between display updates

Individual units may do one or more steps within one simulation update time step. Units whose properties change more rapidly than other units in the simulation may be specified to take multiple time steps within one simulation time step. See individual units for any unitStepRepeats value.