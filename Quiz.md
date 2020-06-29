__*A quiz*__ is a lab in which some input values are unknown
to the user. The user needs to perform and analyze experiments
in order to determine the unknown values.

As of July, 2020, Web Lab 7Q is a quiz.

It may be possible for students familiar with javascript
to obtain the unknown values. Instructors may wish to post copies of the
javascript files which have been minified or obfuscated in order to inhibit this.

Student assignments must require students to turn in a
copy of all their data and analysis work to show that they actually did the work
required to obtain the answers. Students working independently will each get
different quiz unknown values.

We recommend that a regular lab is
also provided in which all input values are known to the user so they can
learn and practice before they attempt the quiz.

In a quiz, unknown input values are covered by buttons displaying ??? When the user
clicks on a ??? button, they are asked to supply a value. The lab tells
the user whether or not they are correct. A correct answer is considered by
the lab to be within some percent of the value used by the lab, e.g., +/- 20%.
That percentage is defined in the method interfacer.checkQuizAnswer in common
JS file process_interfacer.js.

While working a quiz to completion, you must keep the web tab open and
not refresh the tab. Reopening or refreshing the lab page will result in a
new set of unknowns.

Students can show they answered quiz values by clicking the button(s) to
copy data to a table in a popup browser window. They can print that table to
submit to the instructor.

Here is a list of files where additions to a regular lab are made in order to
turn it into a quiz.

__*HTML files*__

In the info html file for the quiz lab, instructions to the user should be
provided.

In the main index.html file for the quiz lab, a field and a button needs to be
added to cover each quiz input field. For example,
here is a field and button to cover the input id="input_field_k_300K". They
must after the variable's input field and must be listed in this order:

```html
  <!-- NEW QUIZ -->
  <p id="field_quiz_transparent_k_300K"></p>
  <input type="button" id="button_quiz_k_300K" value="???"
    onclick="interfacer.checkQuizAnswer(0,0)">
    <!-- checkQuizAnswer argument is process unit index, var index in pu dataHeaders[] -->
```

__*CSS file*__

Style definitions should be supplied for each quiz input cover button and
transparent cover field added to the index.html file.

The border-width of a quiz variable's input field should be set to 0px so that the input
field looks different than the other input fields, since we don't want the user
to be able to change the quiz variable value.

The transparent field should
have its opacity set to 0. Its presence will prevent changes to the input field and
will let the contents of the input field to show through it, once the quiz input
button is hidden after the user supplies a correct value.

__*Process Unit definition files*__

A quiz is composed of one or more process units. Each process unit that defines a lab input variable
needs to have modifications to each of those input variable definitions in the unit definition file.

First, define the array dataQuizInputs. This array is used by
method interfacer.checkQuizAnswer in the common JS file process_interfacer.js.

```javascript
  // define arrays to hold info for variables
  // these will be filled with values in method initialize()
...
  dataQuizInputs : [], // SPECIAL for quizzes, set by interfacer.initializeQuizVars
```

You need the following at the end of the unit's initialize method, with
appropriate variable indexes.

```javascript
    //
    // SPECIAL - THIS LAB IS A QUIZ - set initial values of quiz unknowns
    // requires declaration of dataQuizInputs array at top of this unit
    let qv = [0,1,2]; // list of indexes v of quiz input variables
    interfacer.initializeQuizVars(this.unitIndex,qv);
    //
  }, // END of initialize()
```

__*Quiz methods in common JS files*__

The common JS file process_interfacer.js contains several methods referring to quiz labs:

Method interfacer.initializeQuizVars is called at the end of a process unit's initialize method.
It computes a value of each quiz input variable randomly between the max and min allowed.

Method interfacer.checkQuizAnswer is called by onclick of the ??? overlay buttons in the index.html file.
It asks user for value, and if value is within a specified percentage of the correct value,
alerts the user and sets the visibility of the cover ??? button to hidden.

Method interfacer.copyData checks if processUnits[n]['dataQuizInputs'][v] is true.
If true, then the value of that quiz input variable is displayed as ??? when the user
clicks a Copy Data button in order to get a table of data for the lab.
