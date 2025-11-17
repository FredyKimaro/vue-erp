# Public API & Component Documentation

This project is a Vue 2.5 + Vue Router 3 + Vuetify 1.0 single-page experience that emulates an ERP-style sales console. This document enumerates every public entry point, component, and shared function that the UI exposes so you can confidently extend or integrate with it.

Use this guide to understand how data flows through the EventBus, what each component expects, and how to compose them inside new views.

---

## 1. Runtime & Global Context

| Artifact | File | Responsibilities | Key APIs |
| --- | --- | --- | --- |
| Root entry | `src/main.js` | Boots Vue, installs `VueResource` and Vuetify with the configured palette, attaches the router, and mounts `<App/>` onto `#app`. | Customize Vuetify’s theme via the object passed to `Vue.use(Vuetify, { theme })`. |
| Application shell | `src/App.vue` | Provides the persistent navigation drawer, toolbar menus, avatar controls, routed content container, and footer mount. | `data()` exposes `topmenus` and toolbar menu collections; toggle the drawer with `drawer`. |
| Router | `src/router/index.js` | Defines all navigation endpoints, including nested product tabs and admin data views. | Add child routes under `/index` or `/product` to display additional view components. |
| Event bus | `src/event-bus.js` | A singleton Vue instance that brokers cross-component communication. | Import `EventBus` and call `$emit` / `$on` for decoupled messaging. |

### Router Map

| Path | Name | Component | Notes |
| --- | --- | --- | --- |
| `/` | – | – | Redirects to `/index/gridview`. |
| `/index/gridview` | `gridview` | `components/dataview/gridview.vue` | Grid-style catalog view. |
| `/index/listview` | `listview` | `components/dataview/listview.vue` | Table with CRUD dialog. |
| `/product` | `product` | `components/product.vue` | Redirects to `/product/tab-1` and nests tab routes below. |
| `/product/tab-1…tab-7` | `tab-{n}` | Various files under `components/product/` | Switchable cards rendered inside `tab-top`. |
| `/product/tab-more-{1..3}` | – | `more-link*.vue` | Additional “More” menu targets. |
| `/test` | `test` | `components/test/test.vue` | Simple stub view that toolbar links resolve to. |

---

## 2. Shared Messaging (EventBus)

`EventBus` enables reusable controls (filters, chips, tables) to talk without parent-child coupling. All payloads are plain JavaScript values.

```js
// Listening inside a component
import EventBus from '@/event-bus'

export default {
  mounted () {
    EventBus.$on('custom-search-input', this.applySearch)
  },
  beforeDestroy () {
    EventBus.$off('custom-search-input', this.applySearch)
  }
}
```

| Event | Emitted by | Payload shape | Consumers | Meaning |
| --- | --- | --- | --- | --- |
| `custom-search-input` | `search-input/filter-input.vue` | `string` | `dataview/gridview`, `dataview/listview` | Free-text search propagated to data providers. |
| `input-items-a1` / `-a2` / `-a3` | `filter-input.vue` | `Array<{ text, search }>` | `search-input/filter-input-chip.vue` | Adds “Search”, “Filter on”, or “Group by” chips. |
| `i-got-clicked` | `filter/filter-a.vue` | `string[]` | `filter/filter-a-chip.vue` | Selected quick filters. |
| `custom-filter-name` | `filter/custom-filter.vue` | `string[]` | `filter/custom-filter-value.vue`, `custom-filter-chip.vue` | Persisted custom filter labels. |
| `custom-filter-autoclick` | `filter/custom-filter.vue` | `void` | (Hook available) | Signal that new saved filters exist; no default listener. |
| `custom-filter-clicked` | `custom-filter-value.vue` | `string[]` | `custom-filter-chip.vue` | Filters that the user toggled on. |
| `groupby_select_name` | `groupby/groupby.vue` | `string[]` | `groupby/groupby-chip.vue` | Active built-in groupings. |
| `groupby_dropdown_name` | `groupby/groupby-dropdown.vue` | `string[]` | `groupby-dropdown-chip.vue` | Groupings created in the “Add custom group” panel. |
| `emit-favorite-save` | `favorite/favorite.vue` | `string[]` | `favorite-chip.vue` | Persisted favorite searches after clicking “Save”. |
| `emit-favorite-item` | `favorite/favorite.vue` | `string[]` | `favorite-chip.vue` | Favorites that are currently toggled. |

When adding new consumers, remember to unregister listeners in `beforeDestroy` to avoid memory leaks.

---

## 3. Data Presentation Components

### 3.1 `dataview/gridview.vue`

- **Purpose:** Card-like iterator showing product highlights (`name`, `sales_price`, `on_hand`).
- **Public API:** No props. Use the internal `desserts` array as mock data or replace it with an injected dataset.
- **Data contract:** `desserts` objects must include `internal_reference`, `name`, `sales_price`, `on_hand`, etc. `rowsPerPageItems` controls pagination options.
- **Methods:**
  - `fetchData_custom_search(search: string)` – updates the local `mysearch` binding so Vuetify’s iterator filters items. Automatically wired to the global search event.
- **Events listened:** `custom-search-input`.
- **Usage:**

```vue
<template>
  <gridview />
</template>

<script>
import gridview from '@/components/dataview/gridview'

export default { components: { gridview } }
</script>
```

To feed remote data, replace `desserts` in `data()` with an API result (e.g., fetched via `VueResource` in `created()`).

### 3.2 `dataview/listview.vue`

- **Purpose:** Tabular CRUD surface with selectable rows and an edit dialog.
- **Key data/state:**
  - `headers` – configure columns shown in the `<v-data-table>`.
  - `desserts` – same sample dataset as `gridview`.
  - `selected` – array of currently checked rows.
  - Dialog state (`dialog`, `editedItem`, `editedIndex`) powers inline editing.
- **Methods:**
  - `toggleAll()` toggles select-all state.
  - `changeSort(column: string)` flips sorting.
  - `editItem(item)` opens the edit dialog with a row clone.
  - `deleteItem(item)` removes a row after confirmation.
  - `save()` writes edits back into `desserts`.
  - `fetchData_custom_search(search)` updates `mysearch`.
- **Computed:** `formTitle` (dialog label), `pages` (derived from pagination totals).
- **Watchers:** `dialog` watcher calls `close()` when the dialog is dismissed.
- **Events listened:** `custom-search-input`.
- **Usage tips:** To integrate with a backend, replace the `desserts` array with API data and swap `save()` / `deleteItem()` implementations for asynchronous calls. Keep object shapes consistent with `headers` so Vuetify can render each column.

---

## 4. Search & Filter System

These components work together to manage ad-hoc filters, chips, and saved queries.

### 4.1 `search-input/filter-input.vue`

- **Purpose:** Main search bar with contextual suggestions (“Search…”, “Filter on…”, “Group by…”).
- **APIs:**
  - Emits `custom-search-input` with the raw string on every keystroke (`@input`).
  - Emits `input-items-a1/a2/a3` when the user selects one of the contextual suggestions; payloads are arrays of `{ text, search }` objects.
- **Usage:** Place inside any toolbar. To throttle search, wrap `emit_custom_search` in `lodash/debounce` or similar.

### 4.2 `search-input/filter-input-chip.vue`

- **Purpose:** Shows applied quick search/filter/group chips.
- **APIs:** Listens for `input-items-a*` events to render chips; `remove_input_items_a*()` manipulate the local arrays only, so emit your own event if other consumers must react.

### 4.3 `filter/filter-a.vue`

- **Purpose:** Dropdown of predefined checkbox filters (“My Orders”, “Quotations”, etc.).
- **APIs:** Emits `i-got-clicked` with the `filter_selected` array whenever a checkbox is clicked. Extend `filtersearch_a` to add defaults.
- **Usage example:** Listen to `i-got-clicked` from a Vuex store to keep global filters in sync.

### 4.4 `filter/filter-a-chip.vue`

- Renders the selection from `filter-a.vue`. Deleting a chip simply removes it locally; patch `removefilter_b1` to emit a complementary event if the source data should also clear.

### 4.5 `filter/custom-filter.vue`

- **Purpose:** Rich builder for Boolean/date/number filters.
- **State:** 
  - `myfilters` defines the available field list. Each entry has a `type` that selects which control block (`aaa`..`eee`) to show.
  - `filter_*` arrays provide operator choices for each type (true/false, contains, date comparisons, etc.).
  - Date handling uses `v-date-picker` with helper methods `formatDate`/`parseDate`.
- **APIs:** When users save, `custom_filter_click`:
  - Deduplicates labels, 
  - Pushes the textual summary into `custom_filter_value`,
  - Emits `custom-filter-name` (all saved filters) and `custom-filter-autoclick` (notification hook).
- **Usage guidance:** To persist actual filter expressions, extend `custom_filter_click` to emit a structured payload (field/operator/value) instead of a flat string.

### 4.6 `filter/custom-filter-value.vue`

- **Purpose:** Displays saved custom filters as selectable checkboxes.
- **APIs:** Listens for `custom-filter-name` to populate `items_custom_filter`. Emits `custom-filter-clicked` with `custom_filter_selected` whenever a checkbox is toggled.

### 4.7 `filter/custom-filter-chip.vue`

- Consolidates both saved filters and actively checked filters into removable chips.
- Listens to `custom-filter-clicked` (active) and `custom-filter-name` (saved); removing a chip only mutates the local list.

---

## 5. Grouping Controls

### 5.1 `groupby/groupby.vue`

- Provides the “Group by” dropdown with three quick options.
- Emits `groupby_select_name` containing all checked labels.

### 5.2 `groupby/groupby-chip.vue`

- Mirrors the active groupings as chips that can be manually removed.

### 5.3 `groupby/groupby-dropdown.vue`

- Expansion panel that lets users add additional groupings from a long select list.
- Deduplicates entries inside `groupby_dropdown_value` and emits `groupby_dropdown_name`.

### 5.4 `groupby/groupby-dropdown-chip.vue`

- Chip renderer for custom groupings; deletions are local unless you emit a follow-up event.

---

## 6. Favorites System

### 6.1 `favorite/favorite.vue`

- Dropdown UI for saving named search presets.
- State:
  - `favorite_items` keeps the master list.
  - `favorite_select` contains the currently checked favorites.
  - `favorite_input` binds to the text field inside “Save current search”.
- APIs:
  - `favorite_click(text)` deduplicates and emits `emit-favorite-save`.
  - `emit_favorite_item()` publishes `emit-favorite-item` with the selected favorites.
  - Removing a favorite chip updates `favorite_items`.

### 6.2 `favorite/favorite-chip.vue`

- Listens for both save and select events to keep chips in sync. Removing a chip only alters `favorite_chip`.

When hooking into a backend, intercept `favorite_click` to POST the favorite definition, then update `favorite_items` when the request resolves.

---

## 7. Product Workspace Components

| Component | File | Purpose | Notes |
| --- | --- | --- | --- |
| Product wrapper | `components/product.vue` | Lays out the product detail view (top menu, tab stack, right column) in a 8/4 grid. | Imports `topmenu`, `tab_top`, `tab_bottom`, `rightcol`. |
| Top menu | `product/topmenu.vue` | Displays product title, action buttons (Edit/Create), and menus for Print/Attachments/Action. | Menu contents are placeholder `<v-list>` entries; supply real handlers via the `@click` bindings. |
| Tabs (top strip) | `product/tab-top.vue` | Provides the horizontal icon tabs linked to product child routes plus a “more” dropdown. | Update the `more` array to add additional menu links. |
| Tabs (bottom) | `product/tab-bottom.vue` | Vuetify `<v-tabs>` block with six detail tabs. | Controlled by the local `tab` model. |
| Right column | `product/rightcol.vue` | Shows engagement buttons (send message/log note), follower icons, and a static activity log. | Replace the static card with a dynamic feed sourced from your API. |
| Tab content stubs | `product/on-website.vue`, `on-hand.vue`, `forecasted.vue`, `Product-moves.vue`, `reordering-rule.vue`, `sales.vue`, `bill-of-materials.vue`, plus `more-link*.vue` | Each file currently renders placeholder text and defines a named component. | Replace each template with real data views; keep the file names aligned with router imports. |

All product tab components are routed via the `tab_top.vue` `<router-view>`, so they receive route params if you add them to the router definition.

---

## 8. Miscellaneous Components

| Component | File | Description |
| --- | --- | --- |
| Admin index header | `components/index.vue` | Composes all filter/search/favorite controls above the data views and nests a `<router-view>` for grid/list content. |
| Footer | `components/footer.vue` | A reusable Vuetify footer (`<v-footer app inset>`) with the © text. |
| Test view | `components/test/test.vue` | Minimal stub used by toolbar links. Replace with actual modules as needed. |

---

## 9. Usage & Extension Examples

### 9.1 Reacting to global search

```js
// Inside any component that should filter itself
import EventBus from '@/event-bus'

export default {
  data: () => ({ terms: '' }),
  mounted () {
    EventBus.$on('custom-search-input', this.onSearch)
  },
  beforeDestroy () {
    EventBus.$off('custom-search-input', this.onSearch)
  },
  methods: {
    onSearch (value) {
      this.terms = value
      // apply your filtering logic here
    }
  }
}
```

### 9.2 Adding a new saved filter entry

```js
// Extend the catalog in filter/custom-filter.vue
data () {
  return {
    myfilters: [
      // ...
      { text: 'Delivery Country', type: 'bbb', tag: 'delivery_country' }
    ]
  }
}
```

Because `type: 'bbb'` expects text input, the builder will automatically show the operator select + free-text field.

### 9.3 Registering a new route & tab

1. Create `components/product/quality.vue` with your template.
2. Register the route in `src/router/index.js`:

```js
{ path: '/product/tab-8', name: 'tab-8', component: quality }
```

3. Add a `<router-link>` entry in `product/tab-top.vue` to expose the tab.

### 9.4 Consuming custom filter chips

```js
import EventBus from '@/event-bus'

export default {
  mounted () {
    EventBus.$on('custom-filter-clicked', this.applyFilters)
  },
  methods: {
    applyFilters (labels) {
      // Convert labels like "Order Date is after 05/01/2025" into API params
    }
  }
}
```

---

## 10. Testing & Development Tips

- Run `npm run dev` for the webpack dev server, or `npm run build` for production bundles.
- Components rely on Vuetify 1.x syntaxes (e.g., `slot="activator"`). If you upgrade Vuetify, review these APIs.
- `VueResource` is installed globally but unused; leverage it (or replace with `axios`) for HTTP calls.
- EventBus patterns simplify the current prototype but consider migrating to Vuex for more scalable state management.

By following this reference, you can safely extend any component, add new routes, or integrate real data sources without reverse-engineering the existing code.
