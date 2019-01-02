The file process_units.js is specific to one lab. It defines the JS object processUnits. Object processUnits has a child object that defines one process unit. The contents of object processUnits must be only the process unit child objects. A lab may consist of one or more process units.

Process units are defined as indexed child objects in order to allow object controller to access all of them in a repeat using a numeric index.

The individual unit objects in one simulation may be defined in one or more of the following ways in a single instance of file process_units.js:

(1) defined in the file process_units.js

(2) defined in a separate file using a JS constructor function, then inserted into object processUnits in file process_units.js, e.g., 
```javascript
  processUnits[0] = new puHeatExchanger(0); // [] and () index # must match
```

(3) defined as a JS object in a separate file, then inserted into object processUnits in file process_units.js, e.g.,
```javascript
  processUnits[0] = puReactor; // puReactor is an object defined in file puReactor.js
  processUnits[0].unitIndex = 0; // assign unitIndex to match processUnits index
  // clear for garbage collection
  puHeatExchanger = null;
```

