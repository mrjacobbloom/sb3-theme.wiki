This is a list of the classes that might be added to a block.

Note that these classes will almost always be added to an input/block's `<g>` element, not the path that represents the background. The one major exception is boolean inputs, which are just a `<path>` element.

# Blocks

The block group itself gets the class `block`. The background `<path>` element for each block has the class `block-background`.

## Category Names
* `operators`
* `looks`
* `motion`
* `control`
* `events`
* `insertion-marker` - insertion markers are those "ghost blocks" that appear while you're dragging something. They'll have this class instead of a category name.

## Shapes
* `stack`
* `cap`
* `boolean`
* `number` - formerly reporter, but now there's a string-reporter shape
* `string` - this is new. It's rectangular to match the input
* `hat`
* `c-block` - a normal c-block, like `if` or `repeat until`
* `c-end` - a terminal c-block, like `forever`
* `c-else` - an if-else block

# Inputs
Inputs all receive the `input` class. The background `<path>` element for each input has the class `input-background`. They input will also receive one of the following classes to reflect their type:
* `input-number`
* `input-string`
* `input-dropdown`
* `input-boolean` - this will be on the path itself, as opposed to on a `<group>`