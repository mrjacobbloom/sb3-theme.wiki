This is a working list of Scratch-Blocks themes made using sb3-theme. To have yours added to the list, [open a new issue](https://github.com/Airhogs777/sb3-theme/issues/new).

## Before you can install a theme
sb3-themes are shared as UserScripts. To install them, you'll need a UserScript Manager. Choose one of the options below to install one:
* Firefox: [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/)
* Chrome: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en) (note that Chrome has built-in UserScript support but a UserScript manager will make your life much easier)
* Safari: [Tampermonkey](https://tampermonkey.net/?browser=safari)

Once you've done that, head over to our [Themes Library](https://github.com/Airhogs777/sb3-theme/wiki/Themes-Library) to pick a theme and install it.

## Themes

### Bevel Filter
```javascript
// ==UserScript==
// @name         sb3theme: Bevel Filter
// @author       Airhogs777
// @include      /^.*/(vertical|horizontal)_playground.html?$/
// @grant        none
// @require      https://airhogs777.github.io/sb3-theme/sb3-theme.js
// ==/UserScript==

(function() {
    'use strict';

    // bevel filter created by @as-com and stolen with love from from github.com/tjvr/scratchblocks 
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

    sb3theme.style(`
      .block-background {
        stroke: none;
        filter: url(#bevelFilter);
      `);
})();
```

### PlainText (vertical only)
```javascript
// ==UserScript==
// @name         sb3theme: PlainText
// @author       Airhogs777
// @include      /^.*/vertical_playground.html?$/
// @grant        none
// @require      https://airhogs777.github.io/sb3-theme/sb3-theme.js
// ==/UserScript==

(function() {
    'use strict';

    sb3theme.style(`
      .blocklyMainBackground {
        fill: white !important;
      }
      .block-background {
        fill: white;
        stroke: none;
      }
      .reporter .block-background, .input-background {
        stroke: gray;
        fill: white;
      }
      .insertion-marker > path, .replaceable path {
        fill: #eee !important;
        fill-opacity: 1;
      }
      .block > text, .input text {
        fill: black !important;
      }
      .dropdown-menu {
        background: #f5f5f5 !important;
        border-color: gray !important;
      }
      .dropdown-menu .goog-menuitem {
        color: #555 !important;
      }`);
    sb3theme.onChange(function(name, block, classes, blockData) {
      if(classes.indexOf("c-block") != -1) {
        var lines = [];
        for(i in blockData.inputList) {
          let input = blockData.inputList[i];
          if(input.name.match(/SUBSTACK/)) {
            let line = document.createElementNS( sb3theme.svg.namespaceURI , 'line');
            line.setAttribute("x1", 15);
            line.setAttribute("x2", 15);
            line.setAttribute("stroke", "gray");
            block.appendChild(line);
            lines.push([input, line]);
          }
        }

        function update() {
          for(i in lines) {
            let input = lines[i][0];
            let line = lines[i][1];
            let y1 = input.connection.y_ - input.sourceBlock_.getRelativeToSurfaceXY().y;
            line.setAttribute("y1", y1);
            line.setAttribute("y2", y1 + input.renderHeight);
          }
        }
        update();
        var observer = new MutationObserver(update);
        observer.observe(blockData.svgPath_, {attributes: true})
      }
    });
})();
```