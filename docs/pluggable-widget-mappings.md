# Pluggable widget mappings

The migrator decides how to migrate each Native pluggable widget from a **mapping
catalog**. The built-in catalog covers all 39 Mendix Native pluggable widgets (see
[What gets migrated](what-gets-migrated.md#pluggable-widgets)). With your own mapping file
you can:

- **add** a mapping for a widget that isn't in the catalog, such as your own custom widget
- **change** a built-in mapping
- **turn off** a built-in mapping, so the widget becomes a manual finding

## Commands

```sh
# Show the built-in catalog
migrate mappings list

# Show the catalog with your file merged in
migrate mappings list --mappings ./my-mappings.json

# Check your file
migrate mappings validate ./my-mappings.json

# Make a plan with your file
migrate plan ./MyApp/MyApp.mpr --target-profile Responsive --mappings ./my-mappings.json
```

`mappings list` prints one row per widget: `WIDGET_ID | STRATEGY | TARGET | SOURCE | STATUS`.
`SOURCE` is `builtin` or `customer`.

Mapping files can't be used in interactive mode.

## File format

```json
{
  "catalogVersion": 1,
  "entries": [
    {
      "widgetId": "com.acme.widget.native.CustomCard",
      "strategy": "unwrap",
      "status": "customer-asserted",
      "transforms": [
        { "kind": "slot", "from": "content" },
        { "kind": "drop", "from": "elevation", "reason": "native shadow elevation not migrated" }
      ],
      "notes": "Unwrap the custom card wrapper and keep the widgets inside it"
    },
    {
      "widgetId": "com.mendix.widget.native.badge.Badge",
      "strategy": "manual",
      "status": "customer-asserted",
      "notes": "Company policy: redesign badges by hand on Web"
    }
  ]
}
```

| Field | Required | Description |
|---|---|---|
| `catalogVersion` | Yes | Always `1`. |
| `entries[].widgetId` | Yes | The Native widget ID, as shown by `migrate mappings list` or in the widget's package. An entry with the same ID as a built-in entry replaces it. Each ID may appear only once. |
| `entries[].strategy` | Yes | `same-family` (the Web version of the widget), `closest-alternative` (a different Web widget), `unwrap` (remove the wrapper and keep its content) or `manual` (don't migrate; report it). |
| `entries[].target` | For `same-family` and `closest-alternative` | The Web widget ID. Not allowed for the other strategies. |
| `entries[].status` | Yes | Use `customer-asserted`. Your entries are always recorded as customer-asserted. |
| `entries[].transforms` | No | How each property of the Native widget is carried over. See below. |
| `entries[].notes` | No | Free text, shown in the plan. |
| `entries[].requiresContextSpecializing` | No | `Module.Entity`. The widget is only migrated when the surrounding data view's entity is this entity or a specialization of it. |

### Transforms

| Kind | Shape | Effect |
|---|---|---|
| `copy` | `{ from }` | Carries the property unchanged. |
| `rename` | `{ from, to }` | Carries the value under another property name. |
| `constant` | `{ to, value }` | Sets a Web property, unless an earlier transform already set it. |
| `enum-map` | `{ from, to, map, default? }` | Translates enumeration values. A value that isn't mapped and has no `default` makes the widget a manual finding. |
| `slot` | `{ from, to }` | Moves the widgets inside a content slot. |
| `drop` | `{ from, reason }` | Drops the property and shows `reason` in the plan. |
| `action` | `{ from, to }` | Carries an action, only if it's one of the actions the migrator supports on the Web. |
| `datasource` | `{ from, to }` | Carries a list data source, only if it's a database or microflow data source (or, with `allowWebSafeNanoflow: true`, a nanoflow that works on the Web). |
| `scale` | `{ from, to, factor }` | Multiplies a fixed whole number, for example seconds to milliseconds. |
| `refuse` | `{ reason, when }` | Makes the widget a manual finding with `reason` when `when` holds. |

Any transform can have a condition, so it only applies when another property has a certain
value: `"when": { "from": "<property>", "in": ["<value>", ...] }`, or
`"when": { "from": "<property>", "present": true }`. A list of conditions means all of them
must hold.

The built-in catalog also uses object-list transforms (`object-list`,
`object-list-flatten`, `object-list-drop`, `object-list-build` and `object-list-unwrap`) for
widgets with lists of items, such as charts and the intro screen.

## Safety rules

- **No silent property loss.** Every property of the Native widget must be handled by a
  transform. If one isn't, that widget becomes a manual finding instead of being migrated
  without it.
- **Device APIs stay manual.** Barcode scanner and Notifications can only be set to
  `manual`. A file that maps them to anything else is rejected.
- **The Web widget must be available.** For `same-family` and `closest-alternative`, the
  target widget must be in your project or among the widget packages in the release.
  Otherwise the widget becomes a manual finding.
- Check your file with `migrate mappings validate` before you plan. An invalid file stops
  `plan` with exit code `1`.
