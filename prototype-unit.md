This wiki page describes the elements in a prototypical process unit object definition.

See the wiki page process_units for a list of the methods of registering a unit object with the simulation. Unit objects may be written directly as JS objects, or they may be created from a JS constructor function.

This page lists the top-level variables and the methods which must be included in a unit object. For an individual unit, other variables and methods may be added.

```javascript
process unit (object)
	top-level variables:
		unitIndex // used by this.updateUIparams() method
		name // used by interfacer.copyData()
		unitStepRepeats // specified constant value, used by this.updateState()
		unitTimeStep // computed value, used by this.updateState()
		ssCheckSum // used by this.checkForSteadyState()
		residenceTime // used by controller.checkForSteadyState()
		**other variables that are shared by two or more methods
			or need to be accessed by other units**
	arrays which hold input parameter info:
		dataHeaders[] // parameter name as used in copy data tables
		dataInputs[] // HTML ID of input field
		dataUnits[] // dimensional units (e.g., kg, m, s)
		dataMin[]
		dataMax[]
		dataDefault[] // used when NaN entered as input & to initialize plots
		dataValues[] // current value of parameter for use in copy data tables
                dataQuizInputs[] // needed and true only for quiz input var values unknown to user
	arrays which hold plot data,
	  those required are only those used to display info of this unit:
		profileData[] // for plot type 'profile'
		stripData[] // for plot type 'strip'
		colorCanvasData[] // for plot type 'canvas'
```

```javascript
process unit (object)
	required methods:
		initialize() // called by controller.openThisLab()
		reset() // called by interfacer.resetThisLab()
		updateUIparams() // called by interfacer.updateUIparams() or HTML inputs
		updateInputs() // called by controller.updateProcessUnits()
		updateState() // called by controller.updateProcessUnits()
		updateDisplay() // called by controller.updateDisplay()
		checkForSteadyState() // called by controller.checkForSteadyState()
```
Method initialize will have references to HTML ID's assigned to the dataInputs array.

Any other references to HTML elements should also be placed at the top of this unit's object definition in order to keep all external references in a noticeable location and not buried down in the body of the object definition.

Method updateInputs gets values from other process unit objects and assigns them to this unit's variables. This method should be placed near the top of this unit's definition and identified clearly so that it is easy for the reader to find the inputs. We have tried other ways of defining inputs but find that this is the least abstract, most direct way.

Also to be placed near the top of this process unit's definition and to be identified clearly as such are this unit's output variables which are to be accessed by other process units.
