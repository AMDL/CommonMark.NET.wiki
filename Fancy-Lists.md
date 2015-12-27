This extension provides functionality on par with Pandoc's `fancy_lists` extension. In addition, numerous Unicode list markers are supported.

## Basic unordered list styles

These styles may be toggled via the `FancyListsSettings.Features` property.

- `disc` -- `●`
- `circle` -- `◦`
- `square` -- `▪`
- `none` -- `∙`

**Notes:**

1. `•`, `o` and `` are recognized as style-less bullet list markers if `Bullets` is enabled.

## Basic ordered list styles

These styles may be toggled via the `FancyListsSettings.Features` property.

- `decimal` -- ASCII decimal digits
- `lower-roman` -- lowercase Roman numerals
- `upper-roman` -- uppercase Roman numerals
- `lower-latin` -- lowercase ASCII letters
- `upper-latin` -- uppercase ASCII letters

**Notes:**

1. CommonMark numeric lists are rendered as `decimal` if `OrderedHashes` is enabled.

## Extended numeric list styles

These styles may be toggled via the `FancyListsSettings.NumericListStyles` property.

- `arabic-indic`
- `persian`
- `thai`
- `cambodian`
- `khmer`
- `lao`
- `myanmar`
- `shan`
- `devanagari`
- `bengali`
- `eastern-nagari`
- `gujarati`
- `gurmukhi`
- `kannada`
- `lepcha`
- `malayalam`
- `marathi`
- `oriya`
- `tamil`
- `telugu`
- `tibetan`
- `mongolian`
- `cjk-decimal`
- `fullwidth-decimal`

## Extended alphabetical multiplicative list styles

These styles may be toggled via the `FancyListsSettings.AlphaListStyles` property.

## Extended alphabetical additive list styles

These styles may be toggled via the `FancyListsSettings.AdditiveListStyles` property.
