*June 24, 2020: web lab 7Q is a quiz*

A quiz is a lab in which some input values are unknown
to the user. The user needs to perform and analyze experiments
in order to determine the unknown values.

We recommend that a regular lab is
also provided in which all input values are known to the user so they can
learn and practice before they attempt the quiz.

In a quiz, unknown input values are covered by buttons displaying "???". When the user
clicks on a ??? button, they are asked to supply a value. The lab tells
the user whether or not they are correct. A correct answer is considered by
the lab to be within some percent of the value used by the lab, e.g., +/- 20%.
That percentage is defined in the method interfacer.checkQuizAnswer in common JS file process_interfacer.js.

Here is a list of files where additions to a regular lab are made in order to
turn it into a quiz.

__*HTML files*__

In the info html file for the quiz lab, instructions to the user should be
provided.

In the main index.html file for the quiz lab, a button needs to be added to
cover each input field for input values to be unknown to the user. For example,
here is a button to cover the input id="input_field_k_300K"

```html
<input type="button" id="button_quiz_k_300K" value="???"
   onclick="interfacer.checkQuizAnswer(0,0)">
   <!-- checkQuizAnswer argument is process unit index, var index in pu dataHeaders[] -->
```
__*CSS file*__

Style definitions should be supplied for each ??? button added to the index.html file.

__*Process Unit definition files*__

A quiz is composed of one or more process units. Each process unit that defines a lab input variable
needs to have modifications to each of those input variable definitions in the unit definition file.

First, define the array dataQuizInputs. This array is used in the process unit's initialize method, as
described below, and also in the method interfacer.checkQuizAnswer in the common JS file process_interfacer.js.

```javascript
  // define arrays to hold info for variables
  // these will be filled with values in method initialize()
...
  dataQuizInputs : [], // SPECIAL - set to true only for quiz input vars
```

A new variable, qval, must be defined at the top of the initialize method.
```javascript
  initialize : function() {
    //
    // SPECIAL - THIS LAB IS A QUIZ
    let qval; // initialize qval
```
The array dataQuizInputs and variable qval are used in the code below for each quiz input variable.

For each variable in the process unit that is to be hidden to the user as a quiz input, you need the following at the end of the definitions for that variable in the initialize method. The array dataQuizInputs does not need a value to be specified for non-quiz variables.

```javascript
    // SPECIAL - this is a quiz var - need to set quiz value & put in html input
    // because updateUIparams runs after this
    this.dataQuizInputs[v] = true;
    qval = this.dataMin[v] + Math.random() * (this.dataMax[v] - this.dataMin[v]);
    // both html and jquery method below work
    document.getElementById(this.dataInputs[v]).setAttribute('value',qval); // this is html
    // $("#"+this.dataInputs[v]).val(qval); // this is jquery
```
<i>Future work: Since the code above is the same for all quiz variables, it could be put in a common JS function and then supplied with a list of the process unit indexes and quiz variable indexes. In that case, the variable qval is not needed in the process unit definition.</i>

__*Quiz methods in common JS files*__

The common JS file process_interfacer.js contains two references to quiz labs:

Method interfacer.checkQuizAnswer is called by onclick of the ??? overlay buttons in the index.html file.

Method interfacer.copyData checks if (processUnits[n]['dataQuizInputs'][v]) is true. If true, then the value of that quiz input variable is diplayed as ??? when the user clicks a Copy Data button in order to get a table of data for the lab.
