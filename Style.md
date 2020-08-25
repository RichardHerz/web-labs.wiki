The rule is to design the page layout first for mobile devices in portrait orientation,
then use ```@media``` queries to adjust the layout for desktop and mobile
landscape orientation.

There are two ways to change the layout of simulation elements.

One way is to put all simulation elements inside of a main div and then use absolute
orientation to change the size of the main div and the placement of elements inside of it.

A better way is to put all simulation elements inside of a main div that is of
```class="flex-container"``` with relative positioning. Then, in the default mobile portrait
orientation,
```
.flex-container {
  display: flex;
  flex-direction: column;
}
```
and in the ```@media``` change for desktop orientation
```
@media(min-width: 640px) {
  .flex-container {
    display: flex;
    flex-direction: row;
  }
}
```
