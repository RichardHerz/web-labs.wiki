__*Web Labs*__ is a project of [*ReactorLab.net*](http://reactorlab.net/web-labs/). Our purpose is to provide labs which help users understand physical systems through active participation.

Many of the labs are interactive simulations of physical processes of the type "continuous simulation" or "system dynamics simulation." In this type of simulation, the system evolves continuously as simulation time proceeds. The user can change input parameter values during evolution of the system, thus changing the simulation results.

Some of the labs are not dynamic but provide one set of outputs. This is accomplished in the interfacer object by only commanding the controller object to update the process one time. The tyoe of lab is specified by the object simParams.labType property, whose default is "Dynamic" and whose options include "Single" (point) and "Profile" (data plot).

A lab is composed of one or more JavaScript objects representing process units. Each process unit object contains data describing its current and past state, and methods which provide for changes in the unit's state as simulation time proceeds. A process unit may exchange data with other process units.

Simulation time proceeds in incremental steps. At each step, all process units update their inputs from other units, then update their own state based on their current state and the state of the other units from which they get inputs. The methods by which units update their state involve algebraic and ordinary differential equations, and also may involve partial differential equations. This method of stepping in time is the Euler method of approximate solution of ordinary differential equations. Web Lab's approximate solutions should not be used to design actual systems.

__*Design Philosophy*__

We have chosen to start the Labs using as much plain JavaScript as possible. The exception is the use of jQuery because that is required by the plotting library, flot.js, that we currently use. One reason to use plain JavaScript is that we are new to coding HTML5 and are starting the Labs with a "plain sheet of paper" and are not sure to which, if any, framework to commit.

We have tried to construct labs using one or more "process units" that are independent but which can get and receive data from each other. This independence allows new labs to be constructed with some existing process units and added new ones.

A lot of lines are used to specify the lab units and plot info.

For example, in process_plot_info.js there are many lines like this to specify a plot:

```javaScript
    plotInfo[pnum]['xAxisShow'] = 1; // 0 false, 1 true
    plotInfo[pnum]['xAxisMin'] = 0;
    plotInfo[pnum]['xAxisMax'] = 1000;
    ...
    etc.
```

And in a process unit's initialize method, variables are specified like this:

```javaScript
    initialize : function() {
    //
    let v = 0;
    this.dataHeaders[v] = 'k_300';
    this.dataInputs[v] = 'input_field_RateConstant';
    this.dataUnits[v] = '(units depend on order)';
    this.dataMin[v] = 0;
    this.dataMax[v] = 1000;
    this.dataDefault[v] = 1.0e-7;
    //
    v = 1;
    ...
    etc.
```

The specifications could be shortened by loading values as number-indexed elements to a single array for each example.

This, however, would make the code more difficult to read and write, in my opinion.

And this does result in many lines of code, but they don't all have to be typed separately with use of copy and paste and edit.
