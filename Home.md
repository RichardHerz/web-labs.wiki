__*Web Labs*__ is a project of [*ReactorLab.net*](http://reactorlab.net/web-labs/). The labs are interactive simulations of physical processes of the type "continuous simulation" or "system dynamics simulation." In this type of simulation, the system evolves continuously as simulation time proceeds. The user can change input parameter values during evolution of the system, thus changing the simulation results.

Our purpose is to provide labs which help users understand physical systems through active participation.

__*What's happening*__ (Jan, 2019): Code development is in a hiatus as we are at step 4 in our iterative [development practice](http://reactorlab.net/2016/11/05/web-app-experiments-development-practice/): 1) add functionality, 2) group repeating code in functions and objects, 3) refine user interface, 4) study design principles and incorporate better practice.

A lab is composed of one or more JavaScript objects representing process units. Each process unit object contains data describing its current and past state, and methods which provide for changes in the unit's state as simulation time proceeds. A process unit may exchange data with other process units.

Simulation time proceeds in incremental steps. At each step, all process units update their inputs from other units, then update their own state based on their current state and the state of the other units from which they get inputs. The methods by which units update their state involve algebraic and ordinary differential equations, and also may involve partial differential equations. This method of stepping in time is the Euler method of approximate solution of ordinary differential equations. Web Lab's approximate solutions should not be used to design actual systems.
