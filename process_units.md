The file process_units.js is specific to one lab. It defines the JS object processUnits. Object processUnits contains one or more child objects. Each child object defines one process unit. The contents of object processUnits must be only the process unit child objects.

Process units are defined as indexed child objects in order to allow object controller to access all of them in a repeat using a numeric index. The order of the index numbers does not affect the simulation, however, if you change the order, then the references to other processUnits[] in the process unit definitions must be edited at the specification of inputs to the unit from other units.

The individual unit objects in one simulation may be defined in *one or more* of the following ways in a single instance of file process_units.js:

(1) Defined as an object in the file process_units.js. Web labs 3 and 4 use this method. 

(2) Defined as an object in a separate file, then inserted into object processUnits in file process_units.js, e.g.,
```javascript
let processUnits = new Object();
processUnits[0] = Object.create(puAdiabaticPackedBedPFR);
processUnits[0].unitIndex = 0;
// optionally, clear separate process units for garbage collection
puAdiabaticPackedBedPFR = null;
```
Web lab 8 is an example of method (2).

(3) Defined in a separate file using a class definition or a constructor function, then inserted into object processUnits in file process_units.js, e.g.,
```javascript
  let processUnits = new Object();
  processUnits[0] = new puHeatExchanger(0); // [] and () index # must match
```
__*Method (3) is preferred*__ in order to allow definition of private and public properties and methods in the process units. The current labs include use of all three methods. For example, see labs 1, 5 and 9 for use of method (3).

The number sequence of the units is arbitrary. __*However,*__ the inputs, if present, to a process unit are given using constant unit numbers in the process unit definition file, and those numbers must match the unit numbers in the process_units.js file.
