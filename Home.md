Web Labs is a project of [ReactorLab.net](http://reactorlab.net/web-labs/). The labs are interactive simulations of physical processes of the type "continuous simulation" or "system dynamics simulation." In this type of simulation, the system evolves continuously as simulation time proceeds. The user can change input parameter values during evolution of the system, thus changing the simulation results. 

Our purpose is to provide labs which help users increase their understanding of physical systems through active participation. This involves approximate solutions which should not be used to design actual systems. 

A lab is composed of one or more objects, each of which contains data describing its current and past state and methods which provide for changes in the object's state as simulation time proceeds. An object may receive data from other objects and allow other objects to access its data. 

Simulation time proceeds in incremental steps. At each step, all objects update their inputs from other objects, then update their own state based on their current state and the state of the other objects from which they get inputs. The methods by which objects update their state involve algebraic and ordinary differential equations, and also may involve partial differential equations. This method of stepping in time is the Euler method of approximate solution of ordinary differential equations. Although not currently done here, the method could be altered to use a higher-order Runga-Kutta solution. 

 