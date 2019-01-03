This wiki page describes the elements in a prototypical process unit object definition. 

See the wiki page process_units for a list of the methods of registering a unit object with the simulation. Unit objects may be written directly as JS objects, or they may be created from a JS constructor function. 

This file lists the top-level variables and the methods which must be included in a unit object.

```javascript
	top-level variables:
		unitIndex
		name
		unitStepRepeats
		unitTimeStep 
		ssCheckSum
		residenceTime
		* other variables that are shared by two or more methods
			or need to be accessed by other units *
	arrays which hold input parameter info:
		dataHeaders[]
		dataUnits[]
		dataMin[]
		dataMax[]
		dataInitial[]
		dataValues[]
	arrays which hold plot data,
	  only required are those used to display unit info:
		profileData[]
		stripData[]
		colorCanvasData[]
```


```javascript
	optional methods:
		getInputs
	required methods:
		initialize
		reset
		updateUIparams
		updateInputs
		updateState
		updateDisplay
		checkForSteadyState
```

