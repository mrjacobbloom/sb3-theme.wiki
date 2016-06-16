sb3-theme will store itself in a global object called `sb3theme`. So, to access its methods and properties, you'll write things like `sb3theme.horizontal`.

## Methods
| Name  | Returns | Description | Example |
| --- | ------------- | ----- | --- |
| `addOnChange(function)` | `Void` | add a function that will run every time the number of blocks changes. | [example](https://github.com/Airhogs777/sb3-theme/wiki/Code-Examples#make-stop-block-big) |
| `addFilter(string)` | `Void` | add a filter to the `<defs>` area of the SVG. Input should be a string containing an entire `<filter>` tag and its contents. If the SVG isn't initialized yet, it'll wait until it is. | [example](https://github.com/Airhogs777/sb3-theme/wiki/Code-Examples#add-a-blur-filter-to-the-repeat-block) |
| `getBlocksWithText(string)` | `Array` | returns an array of newly-added SVG groups whose text contains the text `string`. All the text will be separated by spaces, and inputs should be ignored. For example, `wait secs`. Note that this returns the groups, which can contain text, paths (backgrounds, boolean inputs), and even other groups (other inputs, icons). | [example](https://github.com/Airhogs777/sb3-theme/wiki/Code-Examples#add-a-blur-filter-to-the-repeat-block) |
| `getBlocksWithIcon(string)` | `Array` | returns an array of newly-added SVG groups whose icon URL contains the substring `string`. Again, it returns groups, not paths. | [example](https://github.com/Airhogs777/sb3-theme/wiki/Code-Examples#make-stop-block-big) |

## Properties
* `css` = for your convenience, a `<style>` tag to add your styles to.

None of the following properties can be accessed immediately when sb3-theme is initialized. You can access them from within an onChange function:
* `newBlocks` - an array of blocks that have been added in the last onChange event.
* `newInputs` - an array of inputs that have been added in the last onChange event.
* `horizontal` - true if you're in horizontal mode.
* `svg` - the `<svg>` element in which the editor is housed.