## add a blur filter to the repeat block
```html
<script src="sb3-theme.js"></script>
<style>
.myRepeats > path {
  filter: url(#myFilter);
}
</style>
<script>
// "addInit" functions only run when the editor is first opened
sb3theme.addInit(function() {

  // add a blur filter to the SVG
  sb3theme.addFilter(`<filter id="myFilter">
    <feGaussianBlur in="SourceGraphic" stdDeviation="3"/>
  </filter>`);
});

// "addOnChange" functions run whenever the number of blocks changes
sb3theme.addOnChange(function() {

  // find all the SVG groups with the word "repeat"
  var repeats = sb3theme.getBlocksWithText('repeat');

  // give them all the class name "myRepeats"
  repeats.forEach(function(elem) {
    elem.classList.add("myRepeats");
  });
});
</script>
```
Result:

![repeat block with blur filter](https://github.com/Airhogs777/sb3-theme/raw/master/resources/blurred-repeat.png)

## make stop block big
```html
<script src="sb3-theme.js"></script>
<style>
.stop > path {
  transform: scale(1.5);
}
</style>
<script>
sb3theme.addOnChange(function() {

  // find all the SVG groups with the icon 'control_stop.svg'
  var stops = sb3theme.getBlocksWithIcon('control_stop.svg');

  // give them all the class name "stop"
  stops.forEach(function(elem) {
    elem.classList.add("stop");
  });
});
</script>
```
Result:

![a large stop block in horizontal mode](https://github.com/Airhogs777/sb3-theme/raw/master/resources/big-stop.png)

## style all inputs
```html
<script src="sb3-theme.js"></script>
<style>
.input path { /* there are a bunch of kins of inputs to worry about, so this might be too general */
  fill: black;
}
.input text {
  font-family: serif;
  fill: red;
}
</style>
```
Result:

![some blocks with styled inputs](https://github.com/Airhogs777/sb3-theme/raw/master/resources/black-red-inputs.png)