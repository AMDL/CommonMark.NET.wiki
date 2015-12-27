This extension provides functionality on par with Pandoc's `fancy_lists` extension. In addition, numerous Unicode list markers are supported.

## Basic unordered list styles

- `disc` -- `●`
- `circle` -- `◦`
- `square` -- `▪`
- `none` -- `∙`

**Notes:**

1. `•`, `o` and `` are recognized as style-less bullet list markers if `Bullets` is enabled.

## Basic ordered list styles

These features may be turned on/off independently in the `FancyListsSettings.Features` property.

- `decimal`
- `lower-roman`
- `upper-roman`
- `lower-latin`
- `upper-latin`

**Notes:**

1. `decimal` style is rendered by CommonMark numeric lists if `OrderedHashes` is enabled.