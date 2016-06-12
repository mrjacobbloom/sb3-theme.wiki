## add a blur filter to the repeat block
```javascript
//initialize a new Sb3Theme object and store it in the variable "t"
var t = new Sb3Theme();

// "addInit" functions only run when the editor is first opened
t.addInit(function() {

  // add a blur filter to the SVG
  t.addFilter(`<filter id="myFilter">
    <feGaussianBlur in="SourceGraphic" stdDeviation="3"/>
  </filter>`);

  // using CSS, add the filter to all <path> elements directly inside elements with the class "myRepeats"
  t.css.innerHTML += `.myRepeats > path {
    filter: url(#myFilter);
  }`;
});

// "addOnChange" functions run whenever the number of blocks changes
t.addOnChange(function() {

  // find all the SVG groups with the word "repeat"
  var repeats = t.getBlocksWithText('repeat times');

  // give them all the class name "myRepeats"
  repeats.forEach(function(elem) {
    elem.classList.add("myRepeats");
  });
});
```
Result:

![repeat block with blur filter](https://github.com/Airhogs777/sb3-theme/raw/master/resources/blurred-repeat.png)

## make stop block big
```javascript
//initialize a new Sb3Theme object and store it in the variable "t"
var t = new Sb3Theme();

// "addInit" functions only run when the editor is first opened
t.addInit(function() {

  // using CSS, change the styles for children of elements with the class "stop"
  t.css.innerHTML += `
  .stop > path {
    transform: scale(1.5);
  }`
});

// "addOnChange" functions run whenever the number of blocks changes
t.addOnChange(function() {

  // find all the SVG groups with the icon 'control_stop.svg'
  var stops = t.getBlocksWithIcon('control_stop.svg');

  // give them all the class name "stop"
  stops.forEach(function(elem) {
    elem.classList.add("stop");
  });
});
```
Result:

![a large stop block in horizontal mode](https://github.com/Airhogs777/sb3-theme/raw/master/resources/big-stop.png)

## style all inputs
```javascript
    //initialize a new Sb3Theme object and store it in the variable "t"
    var t = new Sb3Theme();

    // "addInit" funcions only run when the editor is first opened
    t.addInit(function() {

      // using CSS, style paths an text inside elements with the class "black"
      t.css.innerHTML += `
      .black > path {
        fill: black;
      }
      .black > g > text { /* the text inside inputs is in another group */
        font-family: serif;
        fill: red;
      }`;
    });

    // "addOnChange" functions run whenever the number of blocks changes
    t.addOnChange(function() {

      // find all the SVG groups of the inputs for all blocks
      var inputs = t.getInputs(t.allBlocks);

      // give them all the class name "black"
      inputs.forEach(function(elem) {
        elem.classList.add("black");
      });
    });
```
Result:

![some blocks with styled inputs](https://github.com/Airhogs777/sb3-theme/raw/master/resources/black-red-inputs.png)