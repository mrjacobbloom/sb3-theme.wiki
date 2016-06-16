## Overview
**sb3-theme** adds a number of [classes](https://github.com/Airhogs777/sb3-theme/wiki/Classes) to `<g>` elements (or in the special case of boolean inputs, `<path>` elements), that make it easy to style Scratch-Blocks. It adds these classes to the following:
* blocks
* inputs
* insertion markers (ghost blocks)

## Using sb3-theme

sb3-theme stores itself in a variable called `sb3theme`. So to access its methods and properties, you'll use the format `sb3theme.addFilter` (etc). I'll highlight the important ones here, but for a full list, see [Methods and Properties](https://github.com/Airhogs777/sb3-theme/wiki/Methods-and-Properties).

### sb3theme.css
sb3-theme automatically creates a `<style>` element for you to add CSS to. This makes it particularly convenient for using in userscripts because you can load the script and add styles in one fell swoop. Personally, I recommend the format `sb3theme.css.innerHtml += ...` to avoid writing over anybody else's styles. But how you use it is up to you.

### sb3theme.addOnChange()
The `addOnChange` function takes a function as its input. Whenever blocks are added that need to be styled, it'll run the input function. 

### sb3theme.getBlocksWithText() and sb3theme.getBlocksWithIcon()
These functions both take a string as input and return an array with the matching blocks that have been added in the last onChange cycle. `getBlocksWithText`'s text will be separated by spaces and all inputs will be ignored. So, for example, you might use "wait secs" as input. `getBlocksWithIcon` just searches for a substring of the icon's URL.

These functions and `addOnChange` are best friends. For example, you might use them together to add a class to all new repeat blocks:
```javascript
sb3theme.addOnChange(function() {

  // find all the blocks with the word "repeat"
  var repeats = sb3theme.getBlocksWithText('repeat');

  // give them all the class "myRepeats"
  repeats.forEach(function(elem) {
    elem.classList.add("myRepeats");
  });
});
```

### sb3theme.addFilter()
This function takes a string and waits until the SVG is initialized. Once everything's ready, it parses that string into a valid SVG node and inserts it into the workspace SVG so that the filter can be applied to blocks.