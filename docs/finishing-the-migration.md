# Finishing the migration

The migrator does the automatic part. What's left is listed in two places:

- the **manual** and **unsupported** findings in the plan, and in the summary `plan` prints
- **`residual.json`**, written next to the plan every time you run `plan`. It's one list of
  everything that wasn't migrated automatically.

## `residual.json`

`residual.json` has one item for each widget that won't be written to its PWA page, and one
item for each manual or unsupported finding. Nothing that was left out is missing from it.
Each item tells you:

| Field | Meaning |
|---|---|
| `page` / `targetPage` | The Native page, and the PWA page to finish. |
| `widgetName` / `widgetKind` | The widget that wasn't migrated, if the item is about a widget. |
| `sourceWidgetMdl` | A text description of the original widget and its properties, so you can rebuild it. |
| `reason` | Why it wasn't migrated. |
| `blockingCode` | A short code for the reason. |
| `suggestedStrategy` | A suggestion for how to deal with it. |
| `decisionNeeded` / `decisionQuestion` | Whether a product decision is needed first, and what to decide. |
| `status` | Always `open` when written. |

The file is overwritten every time you run `plan`, so copy it if you want to keep your own
notes in it. Because the plan is made from the project's current state, re-running `plan`
after you finish items gives you a shorter list.

## A checklist for Studio Pro

1. Open the project in Studio Pro and run a project check. Fix any errors.
2. **Placeholder containers**: every widget the migrator couldn't write is replaced by a
   container named after it, with a note. Replace each one with a real Web widget.
3. **Device-API widgets** (barcode scanner, notifications, camera and similar): choose a
   browser API or a PWA-compatible widget, and design permission prompts and fallbacks.
4. **Actions** that weren't carried over: rewire them. The finding names the exact action.
5. **Layouts**: check the generated `<Layout>_PWA` layouts. Anything the Native layout
   defined itself, such as a header bar or bottom bar, has to be rebuilt.
6. **Styling**: restyle with Web design properties, or review the result of
   `--map-styling` / `--convert-styles`. See [Styling](styling.md).
7. **Settings to review**: layout grid column widths for each screen size, tab container
   behavior, scroll container settings, and text box *required* settings and input masks.
8. **Page access**: check that every `_PWA` page has the right module roles.
9. **Translations**: only one language is carried over. Fill in the others.
10. **Navigation**: check the destination profile's home page and menu, and make any
    changes the migrator couldn't, such as role-based home pages or sub-menus.
11. Test the PWA in a browser, including on the devices you're targeting.
