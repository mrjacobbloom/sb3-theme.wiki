## style all inputs
```html
<script src="//airhogs777.github.io/sb3-theme/sb3-theme.js"></script>
<style>
.input-background {
  fill: black;
}
.input text {
  font-family: serif;
  fill: red !important;
}
</style>
```
Result:

![some blocks with styled inputs](https://github.com/Airhogs777/sb3-theme/raw/master/resources/black-red-inputs.png)

## add a blur filter to the repeat block
```html
<script src="//airhogs777.github.io/sb3-theme/sb3-theme.js"></script>
<style>
.myRepeats .block-background {
  filter: url(#myFilter);
}
</style>
<script>
// add a blur filter to the SVG
sb3theme.addFilter(`<filter id="myFilter"> <feGaussianBlur in="SourceGraphic" stdDeviation="3"/> </filter>`);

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
<script src="//airhogs777.github.io/sb3-theme/sb3-theme.js"></script>
<style>
.stop .block-background {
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

## userscript to make controls black
```javascript
// ==UserScript==
// @name         sb3-theme black controls
// @include     /^.*/(vertical|horizontal)_playground.html?$/
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    var script = document.createElement("script");
    script.setAttribute("src","//airhogs777.github.io/sb3-theme/sb3-theme.js");
    document.head.appendChild(script);

    var style = document.createElement("style");
    style.innerHTML = ".control .block-background {fill: black;}";
    document.head.appendChild(style);
})();
```

## userscript to add bevel filter
(bevel filter created by [@as-com](https://github.com/as-com) and stolen with love from from [tjvr/scratchblocks](https://github.com/tjvr/scratchblocks))
```javascript
// ==UserScript==
// @name         sb3-theme Bevel
// @include     /^.*/(vertical|horizontal)_playground.html?$/
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    var script = document.createElement("script");
    script.setAttribute("src","//airhogs777.github.io/sb3-theme/sb3-theme.js");
    document.head.appendChild(script);
    script.addEventListener("load", function() {
        sb3theme.addFilter(`<filter id="bevelFilter" x0="-50%" y0="-50%" width="200%" height="200%">
            <feGaussianBlur result="blur-1" in="SourceAlpha" stdDeviation="1 1" />
            <feFlood result="flood-2" in="undefined" flood-color="#fff" flood-opacity="0.15" />
            <feOffset result="offset-3" in="blur-1" dx="1" dy="1" />
            <feComposite result="comp-4" operator="arithmetic" in="SourceAlpha" in2="offset-3" k2="1" k3="-1" />
            <feComposite result="comp-5" operator="in" in="flood-2" in2="comp-4" />
            <feFlood result="flood-6" in="undefined" flood-color="#000" flood-opacity="0.7" />
            <feOffset result="offset-7" in="blur-1" dx="-1" dy="-1" />
            <feComposite result="comp-8" operator="arithmetic" in="SourceAlpha" in2="offset-7" k2="1" k3="-1" />
            <feComposite result="comp-9" operator="in" in="flood-6" in2="comp-8" />
            <feMerge result="merge-10">
            <feMergeNode in="SourceGraphic" />
            <feMergeNode in="comp-5" />
            <feMergeNode in="comp-9" />
            </feMerge>
            </filter>`);
    });

    var style = document.createElement("style");
    style.innerHTML = ".block .block-background {filter: url(#bevelFilter); stroke: none;}";
    document.head.appendChild(style);
})();
```