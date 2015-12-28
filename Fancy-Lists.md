This extension provides functionality mostly on par with Pandoc's `fancy_lists` extension. In addition, numerous Unicode list markers are supported.

## Basic unordered list styles

These styles may be toggled via the `FancyListsSettings.Features` property.

- `disc` -- `•`
- `circle` -- `o`
- `square` -- ``
- `none` -- `∙`

## Basic ordered list styles

These styles may be toggled via the `FancyListsSettings.Features` property.

- `lower-roman` -- lowercase Roman numerals
- `upper-roman` -- uppercase Roman numerals
- `lower-latin` -- lowercase ASCII letters
- `upper-latin` -- uppercase ASCII letters

**Notes:**

1. CommonMark numeric lists will be rendered as `type="1"` if `FancyListsFeatures.OutputTypes` is enabled.
1. If dots are used as delimiters, uppercase markers will require at least two spaces after the dot.
1. If parentheses are used as delimiters, only single letters will be recognized as Latin list markers, and at most three letters will be recognized as Roman list markers.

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

- `lower-greek`
- `lower-russian`
- `upper-russian`
- `hiragana`
- `katakana`
- `cjk-earthly-branch`
- `cjk-heavenly-stem`
- `fullwidth-lower-alpha`
- `fullwidth-upper-alpha`

**Notes:**

1. CJK alphabetical styles require at least one space after the comma.
1. Full-width alphabetical styles require at least one space after the dot.
1. Hiragana and Katakana are according to the W3C specification, i.e. base 46 ordinals. This is different from most browsers' behavior.

## Extended alphabetical additive list styles

These styles may be toggled via the `FancyListsSettings.AdditiveListStyles` property.

- `lower-armenian`
- `upper-armenian`
- `georgian`
- `hebrew`

**Notes:**

1. If dots are used as delimiters, at least two spaces after the dot will be required (with the exception of `lower-armenian`).
1. If parentheses are used as delimiters, only single letters will be recognized as markers.