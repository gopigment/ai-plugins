---
name: building-pigment-frames
description: "Use this skill whenever you're building, updating, or troubleshooting a Pigment Frame — a full-page, custom-coded visualisation (JavaScript, canvas, or inline SVG) that reads Pigment data through the PigmentSDK. Reach for it any time a native View (Grid, Chart, KPI) or Board can't produce what's being asked for - a bespoke chart, a custom canvas drawing, an interactive widget, or a standalone page in the left navigation that behaves like a small app. Also use it if a Frame you've already built shows up blank or broken and needs debugging."
metadata:
  base_directory: "/skills/building-pigment-frames"
  includes:
    - "SKILL.md"
---

# Building Pigment Frames

A **Frame** is a standalone, full-page custom visualisation rendered from author-supplied JavaScript that reads Pigment data through the PigmentSDK. Use a Frame only when native Views, Boards, and chart types cannot express the required visual.

## When to Use

- Bespoke visual (canvas, inline SVG, custom DOM) that no native View mode (`Grid` / `Chart` / `KPI`) can produce. No CDN; inline all code.
- Full page in left navigation (like Boards). No Frame widget; a Frame *is* the page.

Frames support Scenarios through the `ScenarioList` binding, see [Scenarios](#scenarios). Only the new `data_sources` / `data_sinks` path supports them, never the legacy `subscribeToVizualization`.

## Tools and Workflow

The Frame JS lives in a file on your filesystem. `tool:create_frame` and `tool:update_frame` take the `path` of that file, never the source itself.

| Tool | Use |
| --- | --- |
| `tool:write_file` | Author the JS file for `tool:create_frame` / `tool:update_frame`. |
| `tool:edit_file` | Change the JS file in place. Prefer it over rewriting the whole file. |
| `tool:copy_file` | Copy a text file that the user gave you (a chat attachment or a stored document) to `/frames/<name>.js`. The server copies the file, so its content does not go into your context. |
| `tool:create_frame` | Create once (name, `path`, bindings, data sources). Errors on name collision. |
| `tool:update_frame` | Push the current file contents to an existing Frame; full replacement of `name`, `path`, `bindings`, `data_sources`. |
| `tool:update_frame_body` | Exact, case-sensitive find-and-replace edits on the body already saved in Pigment. Keeps name, bindings, data sources and data sinks. All-or-nothing: fails if the old text is missing, or matches more than once without the replace-all flag. Returns edit counts, not the new body. It does not read or change your file. |
| `tool:search_frames` | Look frames up. Pass `id` or `name` for one frame, which returns its full definition (`bindings`, `data_sources` and `data_sinks` included, ready for update). Pass neither to list ids + names; add `show_details: true` to get every body too. Empty result means no match. |

0. Identify the data (Metrics & Lists) that you Frames need to read from and write to. The Frame reads Metrics and List Properties directly through **data sources** that shape the rows (`labels`), columns (`values`) and pre-aggregation filters (`selectors`) it needs. The Frame writes back to Lists and Metrics directly through **data sinks** that target a List Item or Metric cell (`item` / `coordinates`) with the new property or cell values (`values`) it needs. Ask the user to confirm the read & write access they want to grant the Frame.
1. Before writing any code, ask the user if they have specific requirements regarding the design of the Frame: encourage them to share a color palette, screenshots, light / dark theme preferences. If the user gives their own design requirements, follow them. Otherwise, use a modern design with a light theme, clean typography, and a neutral color palette with a single accent color.
2. Declare the **bindings** (Metrics, Lists, List Properties, Scenarios) and one **data source** per dataset the Frame reads (see [Data sources](#data-sources)). Warnings: a) rows are capped at 1,000 per window ; b) concurrent subscriptions per Frame are limited to 10 data-source subscriptions and 20 List subscriptions.
3. `tool:write_file` the JS body to a file (e.g. `/frames/revenue-heatmap.js`; for a substantial Frame, write the skeleton first, see rule 7), then `tool:create_frame` once with that `path`. Never re-create (name collision). Use `tool:search_frames` with a `name` if unsure it exists. If the user gives you a file to start from, do not read it and write it again. `tool:copy_file` it to `/frames/<name>.js`, read only the parts you change, change them with `tool:edit_file`, then pass the path of the copy to `tool:create_frame` / `tool:update_frame`.
4. For every later change, `tool:edit_file` the same file, then `tool:update_frame` with the same `path`. A Frame write reads the file at call time, so the file is the source of truth - keep editing it rather than rewriting it from scratch. Use `tool:update_frame_body` only for a small fix when you have no file for the Frame.
5. Make sure to save the changes that you made in the database using `tool:update_frame_body` or `tool:update_frame`. All changes that you make locally (in your context or file you write to) must be saved in the database using these tools to make sure the user can render it.
6. Always resend the complete `bindings`, `data_sources`, and `data_sinks` arrays when calling `tool:create_frame` / `tool:update_frame`; an omitted array drops every entry of that kind. Before `tool:update_frame`, read the current arrays with `tool:search_frames` by `id` or `name`, which returns all three; a bare listing returns none of them.
7. **Grow a large body in the file, not in tool arguments.** A Frame's JS body can be long enough that emitting it whole in one response risks hitting the model's max output size. For a substantial new Frame, `tool:write_file` a working skeleton (IIFE, `#app` setup, `__cleanup`, and clearly unique placeholder markers for the sections still to come — e.g. `// SECTION: subscribe`, `// SECTION: render`, `// SECTION: styles`), then fill each placeholder with `tool:edit_file`, one section at a time. Call `tool:create_frame` / `tool:update_frame` once the file is complete. Your earlier `tool:write_file` and `tool:edit_file` arguments may be removed from your context. Do not rely on remembering the file. To fill a section, use its marker line as old_string. To change text that is already filled, you may need to find it first. Use `tool:grep` with output_mode="content" and a short literal pattern, or `tool:read_file` with a small offset and limit. Prefer not to read the whole file if not needed to avoid filling up context. `tool:read_file` returns up to 500 lines by default, so prefer to set a small limit. A `tool:read_file` result is never evicted, so a big read stays in context.
8. If a Frame write reports the file was not found, the file was never written or the path is wrong: check with `tool:ls`, then `tool:write_file` before retrying.
9. Whenever the user reports a bug (blank page or anything that does not work expectedly), you can ask the user to record the logs using the dedicated buttons in the UI. You will be able to read the recorded logs.

## Publishing

Frame writes are drafts. Only the user can publish.

- `tool:create_frame`, `tool:update_frame` and `tool:update_frame_body` save to the user's private draft. You have no tool to publish or delete a Frame.
- The user sees the draft in the Frame editor ("You are viewing a draft"). Everyone else sees the published version. A new Frame starts published and empty, so nobody else sees your work until the user publishes.
- To publish, the user opens the Frame, selects **Publish** in the header, and confirms. They need edit rights on the Frame. **Discard** deletes the draft.
- A write after a publish starts a new draft from the published version, and the user must publish again. A write before a publish edits the same draft.
- The Frame name is not part of the draft: a rename is live for everyone at once.
- After a publish, writes through data sinks do not ask the user to confirm, unless a user turns confirmation back on in the Frame's **Configure data inputs** setting. You cannot read or change this setting.

When the Frame works, tell the user that it is still a draft and ask them to publish it.

## Sandboxed Runtime

Iframe: `sandbox="allow-scripts"`, opaque origin. Host shell loads `/pigment-sdk.js`, then your file contents as a separate script into `#app`.

**Allowed:** ES2015+ JS, DOM, Canvas, inline SVG/CSS. **Blocked:** network (`fetch`, CDN, `@import`), storage, `alert`/`confirm`/`prompt`, Workers, nested iframes. See [Writing safe Frame code](#writing-safe-frame-code).

**Rules:**
1. The file is pure JS (not HTML). Populate `#app`; no `<script>` wrapper.
2. Wrap in an IIFE; call `root.__cleanup()` before re-init on hot-reload.
3. Layout from `window.innerWidth` / `window.innerHeight` (`#app` has near-zero height).
4. Single-quote HTML attributes in JS strings; avoid multiline template literals in tool args.

```js
(function () {
  'use strict';
  const root = document.getElementById('app');
  if (root.__cleanup) root.__cleanup();
  root.style.cssText = 'position:fixed;inset:0;width:100%;height:100%;overflow:hidden;';
  // subscriptions, render, events ...
  root.__cleanup = function () { /* unsubscribe, remove listeners, clear timers */ };
})();
```

Do not copy the Frame editor placeholder; it omits IIFE cleanup and uses template literals.

## Writing safe Frame code

Follow these rules in every Frame. Check the file against them before every `tool:create_frame` / `tool:update_frame`.

**1. No business data in the code.** Every viewer can read the body. Read data only through `bindings` and `data_sources`. Never write figures, headcount, salaries, personal data, internal codes, customer or account names, team or region labels, or thresholds and targets into code, comments, or sample or fallback data. Read thresholds from a Metric binding. With no data, show an empty state. Literals in skill examples (`'France'`, `42000`) are illustration only.
Allowed: colours, sizes, date formats, currency symbols, units, static UI text.

**2. Never address or mislead the viewer.** Never imitate Pigment dialogs (login, permission, consent), ask the viewer to copy, export, visit a URL or approve something, link outside the workspace, claim authority, misrepresent data, label a control differently from what it does, or hide or overlay controls.
Write through a sink only from a control whose label says what it writes. Never write on load, timer, hover or render, and never repeat writes automatically.
Allowed: UI copy, tooltips, help text, guidance such as "click a bar to filter".

**3. No sandbox primitives or obfuscation.** Use only `window.PigmentSDK`. Never use, even through aliases or strings, and even when not blocked:
- `postMessage`, `MessageChannel`, `BroadcastChannel`, `parent`, `top`, `opener`, `frames`, `frameElement`;
- WebRTC, `<link rel=prefetch|preload|preconnect>`, external URLs in attributes, `srcset`, `href`, CSS `url()`;
- `location`, `target=`, `<meta refresh>`, `history.pushState`, `document.write`;
- `eval`, `new Function`, string timers, `import()`, `<script>`, inline `on*=`, `javascript:` URLs;
- the network, storage and worker APIs above.

No `atob`, `\x`/`\u` escapes, `String.fromCharCode`, string-built identifiers, minified code, `with`, or `Proxy`/`Reflect` tricks.
Allowed: static `innerHTML`, timers with a function, `requestAnimationFrame`, `data:`/`blob:` URLs from Frame data.

## Bindings

JSON array on `create_frame` / `update_frame`. **A binding is only a concept mapping**: it maps a name used in the Frame's JS to a concept in the underlying Pigment model (a Metric, List, List Property, Scenario List, or legacy View). Tool input uses **snake_case** (`metric_id`, `list_id`, `list_property_technical_name`).

| `type` | id field | SDK use |
| --- | --- | --- |
| `Metric` | `metric_id` | `subscribeToDataSource` via data source `values`; `editValue` via a data sink |
| `List` | `list_id` | `subscribeToDataSource` via data source `labels` and `selectors`; `dynamicFilters`; `subscribeToItems`; `addItem`/`editItem`/`deleteItem` via a data sink |
| `ListProperty` | `list_id` + `list_property_technical_name` | `subscribeToDataSource` via data source `values` and `labels`; `editItem` (values map, not the sink itself) |
| `ScenarioList` | none (at most one per Frame) | `subscribeToDataSource` via data source `labels` and `selectors`; `dynamicFilters`; `subscribeToItems`; `editValue` coordinates. See [Scenarios](#scenarios) |
| `View` | `view_id` | legacy `subscribeToVizualization` only, migrate away from it for `subscribeToDataSource` |

**Not supported:** `Variable` and `ListModality` bindings are not supported yet. Do not declare them; to filter on a List use a `List` binding with `selectors` and `dynamicFilters`. When touching an existing Frame that declares one, remove it.

**Important:** the SDK can natively `subscribeToItems` on any `List` binding declared here directly — no `data_source` or `data_sink` needed just to list a List's Items.

## Data sources

**Purpose: read data from the Pigment model.** A data source describes how a Frame can access data. They are declared as a JSON array called `data_sources` and passed to `create_frame` / `update_frame`, next to `bindings`. `data_sources` can only reference existing entities by referencing `bindings` declared above by their names.

Where a binding just grants access to one entity, a data source shapes several of them into a dataset returned via `subscribeToDataSource`. The same binding can back several data sources.

| Field | Role |
| --- | --- |
| `name` | The name used to reference the data source from the code |
| `values` | Where we want to read the data from? How to aggregate data for missing structuring Dimensions? Used as columns of the resulting data |
| `labels` | Which Dimensions (or their properties that are themselves Dimensions) do we want to see and keep? Used as rows of the resulting data |
| `selectors` | What dynamic filtering capability we want to have? Selectors filter the data before `values` aggregate it for missing Dimensions |

We support two kinds of data sources: data source responsible to extract data linked to one or several Metrics and data source on List to extract values linked to some specific properties of the considered List.

Here are the extra constraints for a data source on Metrics:

| Field | Requirements |
| --- | --- |
| `values[i].binding` | Binding of type `Metric`. The Metric we want to extract the data from |
| `labels[i].binding` | Binding of type `List`, or of type `ListProperty` whose property targets a Dimension. Must abide by the Dimension rules below |
| `selectors[i].binding` | Must abide by the same rules as `labels`. Filter applied before aggregation |

_Aggregation._ A data source cannot choose its aggregation: the `aggregator` field of `values` is ignored (do not send it). For Dimensions of the Metric that are not in `labels`, the values are combined with `Sum` when the Metric or Property is of type number or integer. Aggregation does not work on other types of Metric or Property (text, boolean, date, ...). If another method is needed (average, min, max, ...), fetch the rows and compute it in the Frame's JS.

_Dimension rules._ Both `labels` and `selectors` must satisfy, against every Metric specified in `values`:

- Binding of type `List`: that List must be a structural Dimension of the Metric.
- Binding of type `ListProperty`: the List the property is extracted from must be a structural Dimension of the Metric. The property only groups the rows, so the Dimension it targets is never what gets checked.

And for one on a List:

| Field | Requirements |
| --- | --- |
| `values[i].binding` | Binding of type `ListProperty`. The properties we want to extract the data from. Must all belong to the same List |
| `labels[i].binding` | Binding of type `List` or `ListProperty`. Must all belong to the same List as the `values`. Last `labels` must be a binding to the List itself, all others must be properties targeting a Dimension |
| `selectors[i].binding` | Binding of type `ListProperty`, the property targeting a Dimension. Must all belong to the same List as the `values` |

The example below declares a data source on a single Metric declared as `revMetric` in the bindings. It asks for the `monthList` to be used as `labels` and `countryList` to be used as `selectors`. It implicitely implies that `revMetric` must be at least dimensioned by `monthList` and `countryList`. For any Dimension not declared in `labels`, at least `countryList`, it will apply a `Sum` of the values for the countries being asked (or all of them if not specified).

```json
{
  "bindings": [
    { "name": "revMetric", "type": "Metric", "metric_id": "<uuid>" },
    { "name": "monthList", "type": "List", "list_id": "<uuid>" },
    { "name": "countryList", "type": "List", "list_id": "<uuid>" }
  ],
  "data_sources": [
    {
      "name": "revenueByTime",
      "values": [{ "binding": "revMetric" }],
      "labels": [{ "binding": "monthList" }],
      "selectors": [{ "binding": "countryList" }]
    }
  ]
}
```

## Data sinks

**Purpose: write data back to the Pigment model.** `data_sinks` is a field in the Frame manifest, alongside `bindings` and `data_sources`. It lists every Pigment block (List or Metric) the Frame needs to write to, and listing a binding there is what grants write access to it — nothing else does.

**Shared Blocks are writable.** A Frame can read and write a Block shared from another application via a Library (i.e. a Block that lives outside the Frame's own application but was included in a Library shared with it), exactly like any other Block. There is no write restriction specific to shared Blocks.

Each entry is `{ "name": <string>, "binding": <binding name> }`:

| Field | Role |
| --- | --- |
| `name` | The name used to reference this sink from the code, passed as the first argument to `addItem` / `editItem` / `deleteItem` / `editValue` |
| `binding` | Name of a binding declared in `bindings`, of type `List` or `Metric`, identifying what gets written to |

```json
{
  "bindings": [
    { "name": "countryList", "type": "List", "list_id": "<uuid>" }
  ],
  "data_sinks": [
    { "name": "countrySink", "binding": "countryList" }
  ]
}
```

With no writes needed, pass `data_sinks` as an empty array `[]`.

A sink cannot target a `ScenarioList` binding.

## Scenarios

A `ScenarioList` binding (`{ "name": "scenarios", "type": "ScenarioList" }`) stands for the Scenarios of the Frame's Application. It has no id field and a Frame can declare **at most one**. It behaves like a `List` binding whose Items are the Scenario names, with these rules:

- **Data source `labels`:** one row per Scenario (e.g. to compare Scenarios side by side).
- **Data source `selectors`:** filter on some Scenarios before aggregation. A `ScenarioList` selector **requires the same binding in `labels`** of that data source; a selector alone is rejected. To read a single Scenario, keep it in `labels` and narrow it with `dynamicFilters`.
- **No `ScenarioList` in the data source:** the data comes from the Application's default Scenario.
- **`dynamicFilters`:** `{ binding: 'scenarios', selection: ['Base', 'Upside'] }`, Scenario names. **Unlike a List, an empty or missing selection does not mean "all":** for a List it keeps every Item, but for `scenarios` it returns data for the default Scenario only. To get data for all Scenarios, list every Scenario name explicitly in `selection` (get them with `subscribeToItems('scenarios', ...)`).
- **`subscribeToItems('scenarios', ...)`:** returns the Scenario names (`partialResult` is always `false`). Use it to populate a Scenario picker.
- **`editValue`:** add the binding to `coordinates` (`{ scenarios: 'Upside', countryList: 'France', ... }`) to write to a given Scenario. Omitted means the default Scenario. The `ScenarioList` key does not count as a Dimension of the Metric.
- **Not supported:** `data_sinks` on a `ScenarioList` binding (sinks target `List` or `Metric` only), and `addItem`/`editItem`/`deleteItem` on Scenarios.

```json
{
  "bindings": [
    { "name": "revMetric", "type": "Metric", "metric_id": "<uuid>" },
    { "name": "monthList", "type": "List", "list_id": "<uuid>" },
    { "name": "scenarios", "type": "ScenarioList" }
  ],
  "data_sources": [
    {
      "name": "revenueByScenario",
      "values": [{ "binding": "revMetric" }],
      "labels": [{ "binding": "monthList" }, { "binding": "scenarios" }],
      "selectors": [{ "binding": "scenarios" }]
    }
  ]
}
```

```js
// Rows come with labels in `labels` order: [month, scenario name]
window.PigmentSDK.subscribeToDataSource('revenueByScenario', {
  onData: function (data) { /* data.rows[i].labels = ['January', 'Base'] */ },
  onError: function (err) {},
  dynamicFilters: [{ binding: 'scenarios', selection: ['Base', 'Upside'] }]
});
await window.PigmentSDK.editValue('revSink', { monthList: 'January', scenarios: 'Upside' }, 42000);
```

## Naming cheat sheet

Three different identifier kinds show up in Frame JS. Mixing them up is the most common source of runtime errors — use this table to pick the right one:

| Concept | Identifier to use | Where it shows up |
| --- | --- | --- |
| Data source | `data_sources[i].name` | 1st arg of `subscribeToDataSource` |
| Data sink | `data_sinks[i].name` | 1st arg of `addItem` / `editItem` / `deleteItem` / `editValue` |
| List, Metric, ListProperty | Binding `name` (declared in `bindings`) | `values[i].binding` / `labels[i].binding` / `selectors[i].binding` inside a data source definition; `dynamicFilters[i].binding`; the JS object keys of the `values` map passed to `addItem`/`editItem` (one key per property being written); the JS object keys of the `coordinates` map passed to `editValue` (one key per Dimension); 1st arg of `subscribeToItems` (a List binding is read directly, no data source/sink needed) |
| List Item (a.k.a. modality/row of a List) | Friendly Item name, as a plain string, used directly — no binding, no lookup | `item` (2nd arg of `editItem` / `deleteItem`); `dynamicFilters[i].selection` entries; the JS object values of the `coordinates` map passed to `editValue`; Item labels received back from `subscribeToItems`/`subscribeToDataSource` |

## PigmentSDK

Methods: `subscribeToDataSource`, `subscribeToItems`, `addItem`, `editItem`, `deleteItem`, `editValue`. `subscribeToVizualization` still exists but is legacy and should never be used in new code and be removed from existing code.

**Error shape, everywhere:** every `onError` callback (on all `subscribeTo*` methods) and every rejected Promise (`addItem`/`editItem`/`deleteItem`/`editValue`) receives a plain JavaScript `Error` object. Its `.message` is a human-readable string generated by the host — there is no `.code`, `.kind`, or other structured field to branch on. That message is localized to the end user's UI language.

### Data source subscription

Use it to pull data from Pigment for your Frame. You can only pull data from data sources you previously defined into the `data_sources` field. Data source get pulled via `subscribeToDataSource` by passing their name.

`subscribeToDataSource` returns synchronously (not a Promise) a handle with exactly `{ unsubscribe(), updateDynamicFilters(filters), updateScroll(scroll) }` — no other fields. Data itself never comes from that return value; it only arrives via the `onData`/`onError` callbacks passed in `options`.

```js
const dsSub = window.PigmentSDK.subscribeToDataSource('revenueByTime', {
  onData: function (data) { if (!isReady(data)) return; render(data); },
  onError: function (err) { /* show err.message */ },
  dynamicFilters: [], // optional; selections on the data source `selectors`, no selection or empty means All (except `scenarios`: default Scenario only)
  scroll: { offset: 0, numberOfRows: 200 } // optional; only usable on List case, omit to fetch the default window
});
// dsSub.updateDynamicFilters([{ binding: 'countryList', selection: ['France', 'Spain'] }]);
// dsSub.updateScroll({ offset: 200, numberOfRows: 200 });
// dsSub.unsubscribe();
```

#### Data shape

The shape of the `data` received on `onData` is the following:

- `data.rows` is an array made of all the rows pulled from the data set. You should expect one row per combination of `labels` coming with data linked to it on one of the requested `values`. When defining for no `labels`, you should expect to receive one row not more
- `data.rows[i]` contains two fields:
  - `labels` is an array containing the labels you requested in the order defined on the definition of the data source. Entries in this array are either strings, `{ kind: 'blank' }` for a label being explicitly set to unassigned, or `{ kind: 'loading' }` if we are still pulling the label.
  - `values` is an array containing the values you requested in the order defined on the definition of the data source. Each value is either a number, boolean, ISO-8601 date string, item label, plain string, `null` (no value), or `{ kind: 'loading' | 'unknown' }` for a List item reference still resolving or unaccessible. The type you get matches the type of the value you requested.
- `data.rowOffset` is the 0-based index of the first row in `data.rows` within the full data source, i.e. `data.rows[n]` is row `data.rowOffset + n` of the data source.
- `data.totalRowCount` is the total number of rows in the data source, regardless of the requested scroll window.

Applied to the same `revenueByTime` data source defined above (`values: [revMetric]`, summed by default, `labels: [monthList]`, `selectors: [countryList]`), subscribing with no `dynamicFilters` (all countries aggregated together) delivers one row per month:

```json
{
  "rows": [
    { "labels": ["January"], "values": [145285.91] },
    { "labels": ["February"], "values": [156964.98] },
    { "labels": ["March"], "values": [162172.59] }
  ],
  "rowOffset": 0,
  "totalRowCount": 3
}
```

Since no `dynamicFilters` were applied, January's value is `revMetric` summed across every `countryList` item, restricted to that item's data for January. If we filtered on France and Italy instead, January's value would only be the sum of `revMetric` for those two countries' January data.

#### Dynamic filters

`dynamicFilters` items are `{ binding, selection }`:
- `binding` must be a `List` binding, not a `ListProperty` one. In case the `selectors` declared a `ListProperty`, the `binding` used here must be the List being targeted by the property. In other words, the List that we reach from `list_id.list_property_technical_name`.
- `selection` is an array of Item labels of that List to keep. An empty `selection` keeps all the Items. **Exception:** for the `scenarios` binding an empty or missing selection returns the default Scenario only, see [Scenarios](#scenarios)

Dynamic filters apply to `selectors` before aggregation. An unfiltered selector aggregates all its Items together, while a `selection` aggregates only those Items. A filter matching none of the data source's `selectors` is silently ignored.

```js
dsSub.updateDynamicFilters([{ binding: 'countryList', selection: ['France', 'Italy'] }]);
```

Use `updateDynamicFilters` on the existing handle, do not resubscribe when relying on the same data source.

#### Scroll & windowing

`scroll`/`updateScroll` and `data.rowOffset`/`data.totalRowCount` are two sides of the same mechanism:
- Restricted to data sources on Lists. Passing `scroll` on a data source on Metrics has no effect for now but this may change in the future.
- `data.rowOffset`/`data.totalRowCount` are always returned, regardless of whether `scroll` applies.
- `numberOfRows` is limited to 1,000

```js
dsSub.updateScroll({ offset: 200, numberOfRows: 200 });
```

Use `updateScroll` on the existing handle, do not resubscribe when relying on the same data source.

### List subscription

`subscribeToItems` returns synchronously a handle with only `{ unsubscribe() }` — unlike `subscribeToDataSource`, there is no `updateX` method on it.

```js
const listSub = window.PigmentSDK.subscribeToItems('countryList', {
  onData: function (d) { d.items; d.partialResult; },
  onError: function (err) { /* show error */ }
});
```

#### Data shape

The shape of the `d` object received on `onData` is:

- `d.items` is an array of Item names (strings) for the subscribed List — just the friendly names, no ids and no Properties. To fetch List Items with Properties, use `subscribeToDataSource` instead.
- `d.partialResult` is `true` when the List was truncated because it's larger than what a single subscription can return — there is no pagination API for `subscribeToItems`, so show a warning banner in that case. `false` means `d.items` is the complete List.

### Writes

`addItem`, `editItem`, `deleteItem`, and `editValue` all take a **data sink name** as their first argument — the `name` declared in `data_sinks` — never the underlying binding's name. The sink's `binding` resolves to the actual List or Metric being written to.

#### Data shape

All four return a Promise. There is nothing to destructure from either outcome:

- Success: the Promise resolves to an **empty object `{}`** — no created item, no id, no echoed values. The only way to observe the effect of a write is through a subsequent `onData` push on an active subscription covering that data, not through the resolved value.
- Failure: the Promise rejects with a plain `Error` object, same shape as the `onError` callbacks described above — `.message` is a localized, human-readable string with no `.code`/`.kind` field to branch on.

**`addItem` and `editItem`'s `values` map must be keyed by `ListProperty` *binding* names (declared in `bindings`), never by the property's friendly display name** (e.g. `'Country Name'`, `'Birth Date'`). Declare a `ListProperty` binding for every property you intend to write (e.g. `{ "name": "countryNameProp", "type": "ListProperty", "list_id": "<uuid>", "list_property_technical_name": "Country Name" }`), then use that binding's `name` as the key.

```js
// Add a new Item to a List (List bound by the 'countrySink' data sink)
// Keys are ListProperty binding names (e.g. 'countryNameProp'), not friendly property names.
await window.PigmentSDK.addItem('countrySink', { countryNameProp: 'France' });

// Edit an existing Item in a List
await window.PigmentSDK.editItem('countrySink', 'France', { countryCodeProperty: 'FR' });

// Delete an existing Item from a List (same List sink; no ListProperty binding needed)
await window.PigmentSDK.deleteItem('countrySink', 'France');

// Edit a cell value in a Metric (Metric bound by the 'revSink' data sink)
await window.PigmentSDK.editValue('revSink', { 'countryList': 'France', 'timeList': '2024' }, 42000);
```

`addItem(sinkName, values)` / `editItem(sinkName, item, values)`: `item` is the current name of the Item (`editItem` only); `values` is a partial map of `ListProperty` **binding** names (declared in `bindings`) to new values — never the properties' friendly display names.

`deleteItem(sinkName, item)`: `item` is the current name of the Item to delete, as a plain string. It is permanent and removes the Item from the List itself, so treat it as a destructive action. Unless the user explicitly asks otherwise, prefer a confirmation modal in the Frame's own DOM (naming the Item, with distinct "Delete" / "Cancel" buttons, not imitating a Pigment dialog) and a clearly labelled trigger, never on load, timer, hover or render. Disable the control while the Promise is pending and show the rejection's `.message` on failure.

Constraints:
- The sink's `binding` must be of type `List` (not `Metric`, not `ScenarioList`). No `ListProperty` binding is needed.
- It fails (rejected Promise) if the Item does not exist, if the List cannot be retrieved, if the List is a security List, or if the deletion itself fails.
- It does not return anything: remove the Item from the UI only once a subscription pushes the updated data.

`editValue(sinkName, coordinates, value)`: `coordinates` maps each List binding name (dimension) to the selected item label; `value` is `boolean | number | string | null`. To write to a given Scenario, add the `ScenarioList` binding name to `coordinates` (see [Scenarios](#scenarios)).

## Implementation Patterns

### Loading guard

`onData` fires multiple times (loading → final, then again on every refresh). Guard with `isReady()`; zero rows after loading is valid empty.

```js
function hasLoadingKind(arr) {
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i];
    if (typeof item === 'object' && item.kind === 'loading') return true;
  }
  return false;
}
function isReady(data) {
  for (let r = 0; r < data.rows.length; r++) {
    if (hasLoadingKind(data.rows[r].labels) || hasLoadingKind(data.rows[r].values)) return false;
  }
  return true;
}
```

### Lifecycle

- One subscription per data source; filter changes via `updateDynamicFilters`; never resubscribe to refresh.
- Always implement `onError`; show user-visible loading / error / empty states.
- `partialResult`: show warning banner.

### Render and performance

- Prefer canvas/SVG for charts; create once, clear and redraw. Use canvas if `rows × cols > 500`.
- **HiDPI/Retina**: always scale canvas by `devicePixelRatio` — setting canvas dimensions in CSS pixels only (`canvas.width = el.offsetWidth`) causes blurriness on Retina screens because the browser stretches the low-res bitmap to fill the CSS size. Set physical pixels via `canvas.width = el.offsetWidth * dpr; canvas.height = el.offsetHeight * dpr; ctx.scale(dpr, dpr);` and keep CSS size via `canvas.style.width/height`.
- `root.innerHTML` tears down listeners; call `attachEvents()` after each render, or delegate on `root` once.
- Debounce `onData` renders (~16ms) and resize (~120ms). Cache `lastData`.
- Resize: `window.resize` + `ResizeObserver` on `document.documentElement` (host uses `AutoSizer`).
- Tooltips on `document.body`; remove in `__cleanup`.
- For PDF printing, use the browser's native print-to-PDF (`window.print()`) only.

### Cleanup (leak prevention)

In `root.__cleanup`: `unsubscribe()` all subs; `removeEventListener` all named global listeners; `clearTimeout`/`clearInterval`; `cancelAnimationFrame`; `disconnect()` observers; remove `document.body` nodes; set `lastData = null`. Never use anonymous functions for global listeners.

## Legacy version

> **Discouraged, scheduled for decommission.** Frames used to have to plug into a pre-built View (on a List, Metric, or Table) to read anything at all; that is no longer the case — `bindings` + `data_sources` read Metrics and Lists directly, without any View. `subscribeToVizualization` is the legacy path that still reads through a `View` binding, and it only survives in Frames that predate `data_sources`. Never use it in a new Frame. When you touch an existing Frame that still relies on it, offer the user to migrate it to the new `data_sources`-based manifest instead of only patching around it. The rest of this section only exists to understand such legacy code.

- **Backing Views:** legacy Frames needed a backing View on a List, Metric or Table with the right layout. Data sources replace this step entirely.
- **Bindings:** a `View` binding (`view_id`) per View, plus `List` bindings for `pageDefinitions`.
- **Limits:** a Frame that predates `data_sources` shares 15 concurrent subscriptions between `subscribeToVizualization` and `subscribeToDataSource`; rows capped at 1,000 per window. New Frames get 10 for `subscribeToDataSource`, and the host rejects `subscribeToVizualization` with an error.
- **Return value:** like `subscribeToDataSource`, it returns synchronously a handle — here `{ unsubscribe(), updatePageDefinitions(defs), updateScroll(scroll) }`.

```js
const vizSub = window.PigmentSDK.subscribeToVizualization('salesView', {
  onData: function (data) { if (!isReadyViz(data)) return; render(data); },
  onError: function (err) { /* show err.message */ },
  pageDefinitions: [],
  scroll: { offset: 0, numberOfRows: 200 }  // optional; omit to fetch the default window
});
// vizSub.unsubscribe();
// vizSub.updatePageDefinitions([...]);
// vizSub.updateScroll({ offset: 200, numberOfRows: 200 });
```

### Data shape

Column-major: `cells[c][r]`. `cells.length === labels.columns.length`; `cells[c].length === labels.rows.length` (for the current window).

Label paths: `labels.rows[r]` and `labels.columns[c]` are arrays (one entry per pivot level). Use last string entry as display name.

| Visual | Lookup |
| --- | --- |
| 1D bar (one metric) | `cells[0][r]`, row label from `labels.rows[r]` |
| Grouped bars | `cells[c][r]` per column `c` |
| KPI | `cells[0][0]` |

**Cells:** `number | string | boolean | null | { kind: 'loading' | 'unknown' }` (dates as ISO strings). **Labels:** `string | { kind: 'total' | 'blank' | 'loading' }`. Only `'loading'` means not ready.

**Windowed data:** `data.rowOffset` is the 0-based index of the first row in the current window. `data.totalRowCount` is the total number of rows in the View (independent of the window). Use `updateScroll` to page through large datasets; `numberOfRows` is capped at 1,000.

### Page selection

String aliases work for **List** bindings. Pass `{ kind: 'metric' }` as the alias to select specific Metrics from the View by their ID. No scenario placeholder.

```js
// Select by List alias
vizSub.updatePageDefinitions([{ alias: 'countryList', selection: ['France'] }]);

// Select by Metric (selection contains Metric IDs from the View)
vizSub.updatePageDefinitions([{ alias: { kind: 'metric' }, selection: ['metric-id-1'] }]);
```

Use `updatePageDefinitions` on the existing handle; do not resubscribe.

### Loading guard

`onData` fires multiple times (empty → loading → final). Guard with `isReady()`; zero rows after loading is valid empty.

```js
function hasLoadingKind(arr) {
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i];
    if (typeof item === 'object' && item.kind === 'loading') return true;
  }
  return false;
}
function isReadyViz(data) {
  if (!data || !data.labels || !data.labels.columns.length) return false;
  return !hasLoadingKind(data.labels.rows) && !hasLoadingKind(data.labels.columns) && !hasLoadingKind(data.cells);
}
```

### `addItem`/`editItem` by friendly property name

Legacy Frames predating `ListProperty` bindings had no binding to reference for a property, so `addItem`/`editItem` keyed `values` by the property's friendly name directly (e.g. `{ 'Country Name': 'France' }`).
