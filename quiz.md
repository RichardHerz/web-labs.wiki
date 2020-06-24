Quiz labs are under development in June-July, 2020.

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

Here is a list of files where additions to a regular lab are made in order to
turn it into a quiz.

__*HTML files*__

In the info html file for the quiz lab, instructions to the user should be
provided.

In the main index.html file for the quiz lab, a button needs to be added to
cover each input field for input values to be unknown to the user. For example,
here is a button to cover the input id="input_field_k_300K":

```html 
<!-- NEW QUIZ -->
<input type="button" id="button_quiz_k_300K" value="???"
   onclick="interfacer.checkQuizAnswer(0,0)">
   <!-- checkQuizAnswer argument is process unit index, var index in pu dataHeaders[] -->
```
