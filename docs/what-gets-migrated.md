# What gets migrated

This page sums up what the migrator handles in this release. Coverage grows from release
to release, so check the [release notes](../release-notes/README.md) for changes. The plan
made for your own project is always the definitive answer: it lists every element as
automatic, manual or unsupported, and its page fidelity section names every widget that
won't be written.

The migrator never changes or removes your Native pages, layouts, snippets or nanoflows.
It creates PWA versions next to them.

## Automatic

### Pages

- **PWA pages.** Each Native page gets a new Web page in the same module. The name is the
  Native page's name with a trailing `_Native` removed and `_PWA` added. For example,
  `Home_Native` becomes `Home_PWA`, and `Login` becomes `Login_PWA`.
- **Page parameters** are copied.
- **Page access.** The new page gets the same module roles as the Native page.
- **Empty pages.** If none of a page's widgets can be written, the page isn't created
  unless you plan with `--accept-empty-pages`. The plan says which pages this applies to.

### Layouts

- **Generated Web layouts.** For each Native layout your pages use, a Web layout
  `<Layout>_PWA` is generated, based on the Web layout you choose with `--target-layout`
  (default `Atlas_Core.Atlas_Default`). The PWA pages use the generated layout.
- **Placeholder content.** Content that a page puts in the header, footer and other
  placeholders is kept. It goes into the matching placeholder of the Web layout, or, if
  there's none, into the main area, and the plan says so.
- The Native layout's own widgets (for example, a header bar or bottom bar defined *in* the
  layout) aren't converted yet. The plan reports this once per layout.

### Widgets

The page structure is copied in order, keeping nesting and texts.

| Widget | What's carried over |
|---|---|
| Container | Structure and nesting, and its on-click action when that action works on the Web. |
| Layout grid | Rows, columns and their content. Column widths are copied as they are. Review them for each screen size. |
| Scroll container | The Web scroll container with its regions and sizes. A scroll container with only a center region is replaced by its content. |
| Tab container | Tab pages, captions and content. Review the tab behavior, such as the default tab. |
| Text, Title, Static text | Literal text. Text templates with parameters bound to attributes, page parameters, association paths, the surrounding data view's attributes, `format(...)` and simple expressions. A Title becomes an H1 text, because a Title's text can't be stored. |
| Action button, link button | Caption, link style and icon, plus the action when it works on the Web (see Actions below). |
| Data view | Data sources: microflow, page parameter, association, and nanoflow when the nanoflow works on the Web (with arguments from the current object or page parameters). |
| List view | Database and microflow data sources, item content, and an on-click nanoflow when it works on the Web. |
| Text box, text area, check box, date picker | Attribute binding, label, placeholder, password, validation and validation message, formatting, and on-change, on-enter and on-leave actions that work on the Web. |
| Drop-down | Becomes a Combo box. |
| Static and dynamic image | Becomes the Web Image widget, with sizes, thumbnail, enlarge-on-click, responsive, and an on-click microflow without arguments. Percentage heights need Web Image 1.5.0 or later. |
| Footer | Its content. |
| Snippet call | Points to a generated Web snippet `<Snippet>_PWA`. |
| Visibility and editability | Simple visibility expressions and a fixed editable setting. Conditional forms are reported as manual findings. |

**Unsupported widgets aren't silently dropped.** Each one is replaced by a placeholder
container named after the original. The container holds a note and whatever of the
original's content could still be migrated, and it shows up as a manual finding.

### Pluggable widgets

All 39 Mendix Native pluggable widgets are covered by a built-in mapping catalog:

| Strategy | Widgets |
|---|---|
| **Same widget family** (the Web version of the widget) | Accordion, Badge, Bar chart, Column chart, Line chart, Pie/doughnut chart, Carousel, Color picker, Gallery, Gallery text filter (to Data grid text filter), Image, Maps (latitude/longitude markers), Popup menu, Progress bar, Progress circle, Range slider, Rating (to Star rating), Slider, Switch, Video player |
| **Closest alternative** | Radio buttons and Toggle buttons (to radio buttons), Repeater (to a list view), Floating action button (to a button), Activity indicator and Web view (to HTML element), App events (to Events), Signature (needs an image entity in context) |
| **Unwrapped** (the wrapper is removed and its content kept) | Safe area view, Animation, Background gradient, Background image, List view swipe, Intro screen (its screens become containers), Feedback (removed) |
| **Manual** | Barcode scanner, Notifications, Bottom sheet, QR code |

- Properties that have no Web equivalent are listed in the plan. A widget is never migrated
  with properties silently lost. If a property can't be mapped, the widget becomes a manual
  finding.
- If the Web widget isn't in your project yet, its widget package (`.mpk`) is added to your
  project's `widgets/` folder during apply. The release contains the packages. Plan with
  `--no-install-widgets` to turn this off.
- You can add mappings for your own widgets, change built-in ones, or turn them off. See
  [Pluggable widget mappings](pluggable-widget-mappings.md).

### Actions

These actions are carried over on buttons, containers, inputs and pluggable widgets:

- close page, save changes (and close), cancel changes (and close)
- call a microflow (without arguments)
- call a nanoflow that works on the Web, including arguments from the current object or
  page parameters
- show a page, pointed at the PWA page, including passing the current object
- sign out (in popup menus)

### Nanoflows

A nanoflow "works on the Web" when it doesn't use Native-only JavaScript actions. When such
a nanoflow opens a Native page, the migrator copies it to `<Nanoflow>_PWA` and points the
copy at the PWA page. The migrated button calls the copy, and the original nanoflow isn't
changed.

### Navigation

All navigation changes go to the **one Web navigation profile you choose** with
`--target-profile`. No other profile changes.

- **Home page.** The Native profile's home page becomes the chosen profile's home page,
  using the PWA page.
- **Bottom-bar menu items.** These are added to the chosen profile's menu in the same
  order, with glyph icons, and pointed at PWA pages. If any one item can't be resolved,
  none of the menu is migrated automatically.
- **Web navigation that points at Native pages** is repointed at the PWA page. An entry that
  would then be an exact duplicate of another is removed.

### Styling (optional)

By default, Native styling isn't carried over and every dropped style is listed. Two
options carry it over. See [Styling](styling.md).

- `--map-styling exact`: design properties with an identical Web look
- `--convert-styles`: the rest, as generated CSS (approximate)

## Manual: needs a human decision

| Finding | Why |
|---|---|
| **Device-API widgets** (barcode scanner, notifications, camera and similar) | Browsers have no reliable one-to-one equivalent. Choose a browser API or a PWA-compatible widget, and design the permission prompts and fallbacks yourself. No replacement is suggested. |
| **Bottom sheet, QR code, Maps address markers** | There's no matching Web widget, or it needs extra setup such as an API key. |
| **Custom pluggable widgets** not in the catalog | The migrator doesn't know their Web counterpart. Add a mapping or rebuild them. |
| **Actions that aren't carried over** | For example delete, other argument lists, nanoflows that use Native-only JavaScript actions, and non-nanoflow actions on list view items. Each one is listed with its exact target. |
| **Nanoflows that can't be copied** | The nanoflow uses Native-only JavaScript actions, opens the Native page only through a sub-nanoflow, or a different `_PWA` copy already exists. |
| **Text templates and conditions outside the supported set** | For example templates whose parameter kind can't be verified, or conditional visibility on texts, buttons and inputs. |
| **Settings that can't be read** | Some scroll container, tab container and layout grid settings can't be read from the model. Each migrated one is flagged for you to review. |
| **Web profile that can't be rewritten without losing content** | The chosen Web profile holds navigation the migrator can't represent, such as login or not-found pages, role-based home pages, sub-menus, microflow or sign-out items, or image icons. Make the changes in Studio Pro, then plan again. |
| **Page name conflicts** | Two Native pages would get the same PWA name, for example `Home` and `Home_Native`. Rename one and plan again. |
| **Modules without module roles** | A page can't get the right access, so it isn't created. |
| **Existing PWA pages or layouts that differ** | They're never overwritten. Resolve the difference by hand. |
| **Layouts and pages in Marketplace modules** | A generated layout can't be added to a Marketplace module yet. |
| **Translations** | Only one language is carried over. Re-enter the other languages. |

## Unsupported: not possible yet

- **Native widgets outside the supported set**, such as the legacy data grid and Marketplace
  widgets that aren't in the catalog. Recreate them on the PWA page, using the closest Web
  widget.
- **Image and icon-collection navigation icons.** Only glyph icons are carried over.
- Some widget properties have no Web equivalent and are dropped and listed, for example
  button style, the Gallery filter list, Color picker HSL/HSV formats, App events
  resume/online/offline events, list view swipe gestures, and intro screen paging.

## Never carried over

- **Offline behavior, page access review and device-specific layouts.** Choosing a
  destination profile doesn't set any of these up.
- **Native styling**, unless you use the [styling options](styling.md).

## Not applicable

Mendix itself doesn't allow some combinations on Native pages, so they never come up:
for example, core radio buttons or labels on a Native page, or a list view with an
association data source on a Native page.
