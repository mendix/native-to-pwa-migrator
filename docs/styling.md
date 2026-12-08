# Styling

Native and Web styling work differently. By default, the migrator **doesn't carry Native
styling over**: design properties, classes and inline styles are dropped, and every dropped
value is listed in the plan for each widget. Two options carry styling over. You can use
both, alone or together. Both are off by default.

## `--map-styling exact`

```sh
migrate plan ./MyApp/MyApp.mpr --target-profile Responsive --map-styling exact
```

Maps the Native design properties that look the same on Web: bold text, small text, brand
and background colors, and medium spacing. A value is only mapped when:

- your theme leaves that design property at the Atlas default, and
- the mapping has been checked for your Atlas_Core version. In this release that's
  **Atlas_Core 3.20.0**.

Every mapped value is listed in the page's finding, and so is the reason when a value isn't
mapped. Check how each page looks.

In interactive mode, this is the **Map styling** option.

## `--convert-styles`

```sh
migrate plan ./MyApp/MyApp.mpr --target-profile Responsive --convert-styles
```

Converts the rest of the Native styling on migrated containers, texts and buttons (other
design property values, Native classes and inline styles) to CSS. It also gives the
background gradient and the floating action button position their look.

When you apply the plan:

- the CSS is written to `theme/web/_migrated-native-styles.scss`
- `@import "migrated-native-styles";` is added to `theme/web/main.scss`, if it's not there
  yet. If `theme/web/main.scss` doesn't exist, the operation fails.

The conversion is **approximate**. Check how each page looks, and move styles to your own
theme over time.

The generated file is regenerated on every apply. **Don't edit it.** If you edit it, apply
leaves it unchanged and reports a failure. Put your own changes in a different stylesheet.

In interactive mode, this is the **Convert styles to CSS** option.
