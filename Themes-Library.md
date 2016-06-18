This is a working list of Scratch-Blocks themes made using sb3-theme. To have yours added to the list, [open a new issue](https://github.com/Airhogs777/sb3-theme/issues/new).

## Bevel Filter
```javascript
// ==UserScript==
// @name         sb3theme: Bevel Filter
// @author       Airhogs777
// @include      /^.*/(vertical|horizontal)_playground.html?$/
// @grant        none
// @require      https://airhogs777.github.io/sb3-theme/sb3-theme.js?a=3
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