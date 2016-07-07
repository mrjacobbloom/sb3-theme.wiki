**sb3-theme** adds a number of [classes](https://github.com/Airhogs777/sb3-theme/wiki/Classes) to `<g>` elements (or in the special case of boolean inputs, `<path>` elements), that make it easy to style Scratch-Blocks. It adds these classes to inputs, blocks, and more.

## Other automatic styles
sb3-theme automatically styles a few things, which makes it easier to write themes.
* Dropdown menus
  * The arrow now inherits its fill and stroke style from its parent menu.
  * if `sb3theme.options.menuColors` is set to true (it is by default), dropdown menus will automatically have the background and border color of the block that created them.

## Coding with sb3-theme

sb3-theme stores itself in a variable called `sb3theme`. Some of its most important methods and properties are highlighted below; for a full list, see [Methods and Properties](https://github.com/Airhogs777/sb3-theme/wiki/Methods-and-Properties).

### sb3theme.style()
sb3-theme automatically creates a `<style>` element for you to add CSS to and stores it in the property `sb3theme.css`. Use the function `sb3theme.style(css_code)` to add new styles to it. This makes it particularly convenient for using in userscripts because you can load the script and add styles in one fell swoop.

### sb3theme.colors
This variable is mapped to Blockly's colors database, so it gives you direct control over the coloring for all blocks that are created going forward. Note that colors must be 6-digit hexidecimal. See the example in the next section for how to use it.

### sb3theme.onLoad(function() {...})
This function takes a function as its input, which is run when the Blockly workspace is initialized. This is useful for setting `sb3theme.colors` (which isn't available until then). For example:
```javascript
sb3theme.onLoad(function() {
    sb3theme.colors.motion.primary = "#FF0000"; // make motion blocks red
});
```
### sb3theme.onNew(function(name, block, classes, blockData) {...}) and sb3theme.onChange(...)
The `onNew` method takes a function as its input. Whenever blocks are added that need to be styled, it'll run the input function for each block. `onChange` functions take the same arguments and run whenever a block's shape changes. Its input function should have 4 arguments: `name` is the block's official [name](https://github.com/Airhogs777/sb3-theme/wiki/Block-Names) within Scratch, `block` is the SVG group, `classes` are the classes that sb3theme has added to the block, and `blockData` is Blockly's internal data about the block.

For example, you might use them together to add a class to all new repeat blocks:
```javascript
sb3theme.onNew(function(name, block, classes, blockData) {

  // see if the block-name contains the word "repeat"
  var isRepeat = (name.indexOf("repeat") != -1);

  // if it does, add the class "myRepeats"
  if(isRepeat) {
    block.classList.add("myRepeats");
  }
});
```

### sb3theme.addFilter()
This function takes a string as input. If the SVG isn't initialized yet, it waits until everything's ready. Then it parses that string into a valid SVG node and inserts it into the workspace SVG so that the filter can be applied to blocks.

## Example: make control blocks black
```javascript
// ==UserScript==
// @name         make control blocks black
// @include      /^.*/(vertical|horizontal)_playground.html?$/
// @grant        none
// @require      https://airhogs777.github.io/sb3-theme/sb3-theme.js
// ==/UserScript==

(function() {
    'use strict';

    sb3theme.style(`
      .control .block-background {
        fill: black;
      }
      .control > text {
        font-family: serif;
      }`);
})();
```

Result:

![repeat block with black fill](https://github.com/Airhogs777/sb3-theme/raw/master/resources/black-serif-repeat.png)
![black blocks in the horizontal editor](https://github.com/Airhogs777/sb3-theme/raw/master/resources/black-flyout.png)

#### [See more code examples.](https://github.com/Airhogs777/sb3-theme/wiki/Code-Examples)