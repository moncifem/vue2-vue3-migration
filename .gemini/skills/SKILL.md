---
name: vue2-to-vue3-migration
description: "Systematically migrates Vue.js 2 codebases to Vue.js 3, focusing on a technical stack upgrade while preserving all business logic. Triggers on phrases like 'Vue 2 to 3 migration', 'upgrading Vue', 'Options API to Composition API', or 'upgrade Vue version'."
---

# Vue 2 to Vue 3 Migration Skill

This skill performs a comprehensive, zero-regression migration of a Vue.js 2 codebase to Vue.js 3. It follows a strict phase-based workflow that mirrors the official migration guide, executes changes in the correct dependency order, and verifies at every meaningful checkpoint.

---

## CRITICAL RULES

1. **Read the Guide First**: Before ANY migration work, you **MUST** locate and read the `v3-migration-guide` folder in the project. Read every file in `v3-migration-guide/src/breaking-changes/`. If the folder does not exist or is empty, **STOP** and ask the user to provide it.
2. **Audit Before Planning**: Before creating a migration plan, you **MUST** scan the actual codebase to inventory which Vue 2 patterns are present. Never assume — detect.
3. **No Business Logic Changes**: This is a purely technical stack upgrade. Preserve all existing functionality exactly as-is. Do not refactor, optimize, or "improve" code beyond what is strictly required for Vue 3 compatibility.
4. **Correct Dependency Order**: Changes must follow the phased order defined below. Infrastructure first, then core framework changes, then ecosystem, then cleanup. Within each phase, follow the prescribed sequence.
5. **Verify at Phase Boundaries**: Run the build command after completing each phase (not after an arbitrary file count). If the build fails, fix all errors before advancing to the next phase. If using the compat build, also check for new deprecation warnings.
6. **Git Checkpoint per Phase**: After each phase passes its build verification, create a git commit. This provides rollback points if a later phase introduces issues.
7. **Third-Party Libraries Are Blockers**: If a Vue 2 dependency has no Vue 3 compatible version, **STOP** and report it to the user before proceeding. Do not silently skip it.
8. **Do Not Add Noise Comments**: Do not add migration-reference comments to files. The git history is the documentation. Code should be clean after migration, as if it was always written for Vue 3.

---

## PHASE 0: Analysis & Strategy Selection

This phase produces the migration plan. No code changes are made.

### Step 0.1 — Read the Migration Guide

Read ALL files in `v3-migration-guide/src/`, with special attention to:
- `breaking-changes/index.md` (master list of all breaking changes)
- `migration-build.md` (the compat build approach)
- `recommendations.md` (ecosystem upgrade recommendations)

### Step 0.2 — Codebase Audit

Scan the target codebase and produce an **Impact Report** listing which of the following Vue 2 patterns exist, how many occurrences of each, and in which files. Check for ALL of the following:

#### Global API Usage
- [ ] `new Vue(` — entry point instantiation
- [ ] `Vue.component(` — global component registration
- [ ] `Vue.directive(` — global directive registration
- [ ] `Vue.mixin(` — global mixins
- [ ] `Vue.use(` — plugin installation
- [ ] `Vue.prototype.` — global instance properties
- [ ] `Vue.extend(` — component extension
- [ ] `Vue.set(` / `Vue.delete(` / `this.$set` / `this.$delete` — reactivity helpers
- [ ] `Vue.nextTick(` / `this.$nextTick(` — tick utilities
- [ ] `Vue.observable(` — reactive state
- [ ] `Vue.config.productionTip` — removed config
- [ ] `Vue.config.ignoredElements` — custom element config
- [ ] `Vue.config.keyCodes` — custom keycode aliases

#### Template & Directive Patterns
- [ ] `v-model` on components (prop/event changes: `value`→`modelValue`, `input`→`update:modelValue`)
- [ ] `.sync` modifier usage (replaced by `v-model:propName`)
- [ ] `.native` modifier on `v-on` (removed entirely)
- [ ] `v-if` and `v-for` on the same element (precedence reversed)
- [ ] `v-bind="object"` combined with individual bindings (merge order changed)
- [ ] Numeric `keyCode` modifiers (e.g., `@keyup.13`) — removed
- [ ] Filters (`{{ value | filterName }}`) — removed entirely
- [ ] `<template v-for>` with `key` on children (must move to `<template>`)
- [ ] `slot` attribute / `slot-scope` (old slot syntax)
- [ ] `inline-template` attribute — removed

#### Component Patterns
- [ ] `data` as a plain object on root instance (must be a function)
- [ ] `beforeDestroy` / `destroyed` lifecycle hooks (renamed to `beforeUnmount` / `unmounted`)
- [ ] `$listeners` usage (removed, merged into `$attrs`)
- [ ] `$children` usage (removed, use template refs)
- [ ] `$scopedSlots` usage (removed, use `$slots`)
- [ ] `$on` / `$off` / `$once` — event bus pattern (removed)
- [ ] `functional: true` or `<template functional>` (functional component syntax changed)
- [ ] Components without `emits` option (needed to replace `.native`)
- [ ] `props` default functions using `this` (no longer has access)
- [ ] `@hook:` event listeners (prefix changed to `vue:`)

#### Render Function & Advanced Patterns
- [ ] `render(h)` — h is now a global import
- [ ] `this.$createElement` usage
- [ ] VNode structure manipulation
- [ ] Custom directives with old hooks (`bind`, `inserted`, `update`, `componentUpdated`, `unbind`)
- [ ] `$destroy()` calls

#### Transition / Animation
- [ ] `v-enter` / `v-leave` CSS classes (renamed to `v-enter-from` / `v-leave-from`)
- [ ] `<transition>` as component root (no longer triggers from outside)
- [ ] `<transition-group>` without explicit `tag` (no longer renders wrapper)
- [ ] Transition props: `enter-class`, `leave-class` (renamed to `enter-from-class`, `leave-from-class`)

#### Ecosystem Dependencies
- [ ] `vue-router` version (needs v4)
- [ ] `vuex` version (needs v4, or migrate to Pinia)
- [ ] `vue-loader` version
- [ ] `@vue/cli-service` or similar build tools
- [ ] Third-party Vue 2 component libraries (e.g., Vuetify, Element UI, Ant Design Vue, BootstrapVue)
- [ ] Third-party Vue 2 plugins or utilities
- [ ] `@vue/composition-api` polyfill (remove after migration)

### Step 0.3 — Strategy Decision

Based on the audit, choose a migration strategy and present it to the user for approval:

**Strategy A: Migration Build (Recommended for large codebases or projects with many third-party dependencies)**
- Uses `@vue/compat` to run Vue 3 with Vue 2 compatibility mode
- Allows incremental migration while keeping the app functional
- Shows deprecation warnings for remaining Vue 2 patterns
- Use this when: >50 components, heavy third-party dependency usage, or the team needs to ship during migration

**Strategy B: Direct Migration (Recommended for small-to-medium codebases with few dependencies)**
- Upgrades directly to Vue 3 without compat layer
- Faster for small projects, cleaner result
- Use this when: <50 components, minimal third-party dependencies, dedicated migration window available

### Step 0.4 — Present the Migration Plan

Deliver to the user:
1. The **Impact Report** from Step 0.2 (patterns found, occurrence counts, affected files)
2. The **recommended strategy** with justification
3. A **phase-by-phase plan** listing the specific changes for THIS codebase (not generic — tailored to what was found in the audit)
4. Any **blockers** (third-party libraries without Vue 3 support, known limitations)
5. **Estimated scope** (number of files affected per phase)

**Wait for user approval before proceeding.**

---

## PHASE 1: Infrastructure & Entry Point

This phase upgrades the foundation. After this phase, the app should boot (possibly with compat warnings).

### Step 1.1 — Upgrade Dependencies in `package.json`

**If using Strategy A (Migration Build):**
```
vue: ^3.1.0
@vue/compat: ^3.1.0
```
Add alias in build config so `vue` resolves to `@vue/compat`.

**If using Strategy B (Direct):**
```
vue: ^3.x.x
```
Remove `vue-template-compiler` (replaced by `@vue/compiler-sfc`).

Update build tooling:
- `vue-loader` → v16+ (for webpack) or migrate to Vite
- `@vue/cli-service` → v5+ or migrate to Vite with `create-vue`
- Update `eslint-plugin-vue` to version supporting Vue 3 rules

### Step 1.2 — Update App Entry Point

Transform the root instance creation:

```javascript
// BEFORE (Vue 2)
import Vue from 'vue'
import App from './App.vue'
import router from './router'
import store from './store'

Vue.config.productionTip = false

new Vue({
  router,
  store,
  render: h => h(App)
}).$mount('#app')

// AFTER (Vue 3)
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import store from './store'

const app = createApp(App)
app.use(router)
app.use(store)
app.mount('#app')
```

### Step 1.3 — Migrate Global API Calls

Transform all global registrations to use the app instance:

| Vue 2 | Vue 3 |
|-------|-------|
| `Vue.component('name', comp)` | `app.component('name', comp)` |
| `Vue.directive('name', dir)` | `app.directive('name', dir)` |
| `Vue.mixin(mixin)` | `app.mixin(mixin)` |
| `Vue.use(plugin)` | `app.use(plugin)` |
| `Vue.prototype.$foo = bar` | `app.config.globalProperties.$foo = bar` |
| `Vue.config.ignoredElements` | `app.config.compilerOptions.isCustomElement` |

Remove:
- `Vue.config.productionTip = false` (no longer exists)
- `Vue.config.keyCodes` (no longer exists)

### Step 1.4 — Configure Compat Mode (Strategy A Only)

```javascript
// vue.config.js or vite.config.js
import { createApp } from 'vue'

const app = createApp(App)

app.config.compilerOptions.compatConfig = {
  MODE: 2 // Enable full Vue 2 compat mode globally
}
```

Or in build config (vue.config.js / webpack / vite):
```javascript
// Webpack
module.exports = {
  chainWebpack: config => {
    config.resolve.alias.set('vue', '@vue/compat')
    config.module
      .rule('vue')
      .use('vue-loader')
      .tap(options => ({ ...options, compilerOptions: { compatConfig: { MODE: 2 } } }))
  }
}
```

### CHECKPOINT: Run `npm run build` (or equivalent). The app must compile. If using Strategy A, compat deprecation warnings are expected — they will be resolved in subsequent phases.

---

## PHASE 2: Core Breaking Changes

Migrate in this specific order. Each sub-phase targets a category of breaking changes.

### 2.1 — Data Option
- Convert any root-level `data: { ... }` objects to `data() { return { ... } }` functions.
- If mixins use `data`, verify shallow merge behavior is acceptable (Vue 3 merges only root-level properties, not deep).

### 2.2 — Lifecycle Hook Renames
- `beforeDestroy` → `beforeUnmount`
- `destroyed` → `unmounted`
- Apply in all components, mixins, and composables.

### 2.3 — v-model Changes
- Component `v-model` prop: `value` → `modelValue`
- Component `v-model` event: `this.$emit('input', val)` → `this.$emit('update:modelValue', val)`
- Replace `.sync` modifier: `v-bind:title.sync="val"` → `v-model:title="val"` (prop stays `title`, event becomes `update:title`)
- Check for custom `model` option in components and remove it (no longer needed).

### 2.4 — Removed `.native` Modifier & `emits` Option
- Remove all `.native` modifiers from `v-on`.
- Add `emits` option to every component that emits events. This tells Vue 3 which events are component events vs native DOM events.
- Events NOT listed in `emits` will be treated as native DOM listeners on the root element.

### 2.5 — `$listeners` Removal
- Remove all `$listeners` references.
- `$attrs` now includes event listeners (prefixed with `on`, e.g., `onClick`).
- Replace `v-on="$listeners"` with `v-bind="$attrs"` (which now includes both attributes and listeners).
- If a component uses `inheritAttrs: false` and manually spreads `$attrs` and `$listeners`, consolidate to just `$attrs`.

### 2.6 — `$children` Removal
- Replace `this.$children` access with template refs (`ref="child"` + `this.$refs.child`).

### 2.7 — `$scopedSlots` Removal & Slots Unification
- Replace `this.$scopedSlots.name(props)` → `this.$slots.name(props)`
- Replace `this.$scopedSlots` → `this.$slots`
- All slots are now functions.

### 2.8 — Event Bus Removal (`$on`, `$off`, `$once`)
- Identify all event bus patterns (typically `const bus = new Vue()` or `Vue.prototype.$bus`).
- Replace with a third-party emitter library (`mitt` or `tiny-emitter`) or refactor to props/events, provide/inject, or Pinia store as appropriate.

### 2.9 — Filters Removal
- Replace all template filters `{{ value | filterName }}` with method calls `{{ filterName(value) }}` or computed properties.
- If global filters exist (`Vue.filter`), convert them to methods on `app.config.globalProperties` or shared utility functions.

### 2.10 — Functional Components
- Remove `functional: true` from component options.
- Remove `<template functional>` from SFCs.
- Convert functional components to either plain functions `(props, { slots, attrs, emit }) => h(...)` or standard stateful components (preferred for SFCs).

### 2.11 — Render Function Changes
- `render(h) { ... }` → `render() { ... }` with `import { h } from 'vue'`
- Flatten VNode data structure (nested `attrs`, `on`, `domProps` → flat props).
- `this.$createElement` → imported `h`.
- `this.$scopedSlots.default({})` → `this.$slots.default({})`.

### 2.12 — Custom Directives Hook Renames
| Vue 2 Hook | Vue 3 Hook |
|------------|------------|
| `bind` | `beforeMount` |
| `inserted` | `mounted` |
| `update` | *(removed — use `updated`)* |
| `componentUpdated` | `updated` |
| `unbind` | `unmounted` |

New hooks available: `created`, `beforeUpdate`, `beforeUnmount`.
Access component instance via `binding.instance` (not `vnode.context`).

### 2.13 — Transition Changes
- CSS: `v-enter` → `v-enter-from`, `v-leave` → `v-leave-from`
- Props: `enter-class` → `enter-from-class`, `leave-class` → `leave-from-class`
- `<transition-group>`: if it relied on the default `<span>` wrapper, add `tag="span"` explicitly.

### 2.14 — Key Attribute Changes
- Remove `key` from `v-if`/`v-else`/`v-else-if` branches (auto-generated in Vue 3; manual keys must be unique per branch).
- Move `key` from children inside `<template v-for>` to the `<template>` tag itself.

### 2.15 — v-if / v-for Precedence
- If `v-if` and `v-for` are used on the same element, refactor: wrap with `<template v-for>` and put `v-if` on the inner element, or use a computed property to filter first.

### 2.16 — Miscellaneous Removals
- `Vue.extend()` → `defineComponent()` or plain objects with `extends` option.
- `Vue.set()` / `Vue.delete()` / `this.$set()` / `this.$delete()` → direct property assignment/deletion (Proxy-based reactivity handles this).
- `Vue.observable()` → `reactive()` from Vue 3.
- `propsData` option → second argument to `createApp(Comp, { props })`.
- `inline-template` attribute → use default slot or other patterns.
- `@hook:mounted` → `@vue:mounted`, `@hook:beforeDestroy` → `@vue:beforeUnmount`, etc.
- Numeric keyCode modifiers (`@keyup.13`) → named keys (`@keyup.enter`).
- `$destroy()` calls → remove (app lifecycle is managed by `app.unmount()`).
- `v-bind` merge order: if `v-bind="obj"` is used alongside individual bindings, place `v-bind="obj"` first (later attributes override).

### 2.17 — Attribute Coercion & `$attrs` Includes Class/Style
- `$attrs` now includes `class` and `style`. If a component uses `inheritAttrs: false` and manually applies `$attrs`, verify that `class` and `style` are handled correctly (they might be applied twice).
- Boolean attribute coercion: `false` is now rendered as `attr="false"` instead of being removed. Use `null` / `undefined` to remove attributes.

### CHECKPOINT: Run `npm run build`. The app must compile with zero errors. If using Strategy A, remaining compat warnings should be minimal and documented.

---

## PHASE 3: Ecosystem Upgrades

### 3.1 — Vue Router (v3 → v4)
Key changes:
- `new Router()` → `createRouter()`
- `mode: 'history'` → `history: createWebHistory()`
- `mode: 'hash'` → `history: createWebHashHistory()`
- `router.onReady()` → `router.isReady().then()`
- `<router-link>` no longer renders `<a>` tag in all cases by default
- `router.match()` → `router.resolve()`
- All navigation guards become async (return value instead of `next()`)
- Route `parent` property removed
- Catch-all `*` route: `path: '*'` → `path: '/:pathMatch(.*)*'`

### 3.2 — State Management (Vuex v3 → v4, or Pinia)
**If staying with Vuex:**
- `new Vuex.Store()` → `createStore()`
- `app.use(store)` instead of passing to Vue constructor

**If migrating to Pinia (recommended by Vue team):**
- Create Pinia instance and install via `app.use(createPinia())`
- Convert each Vuex module to a Pinia store (`defineStore`)
- Map getters → computed, mutations+actions → actions
- No more mutations (actions directly mutate state)

### 3.3 — Third-Party Library Upgrades
For each third-party Vue 2 library found in the audit:
1. Check if a Vue 3 compatible version exists
2. If yes: upgrade and apply any required API changes
3. If no: report to user and discuss alternatives
4. Common migrations:
   - Vuetify 2 → Vuetify 3
   - Element UI → Element Plus
   - Ant Design Vue 1.x → Ant Design Vue 3.x/4.x
   - BootstrapVue → bootstrap-vue-next
   - Vue-i18n v8 → v9 (`createI18n()`)
   - Portal-Vue → built-in `<Teleport>`
   - `@vue/composition-api` → remove entirely (built into Vue 3)

### CHECKPOINT: Run `npm run build`. The app must compile cleanly.

---

## PHASE 4: Finalization

### 4.1 — Remove Compat Layer (Strategy A Only)
- Remove `@vue/compat` from dependencies
- Remove compat aliases from build config
- Remove `compatConfig` from app and components
- Switch `vue` import to standard Vue 3

### 4.2 — Build Tooling Modernization (Optional — propose to user)
If the user approves:
- Vue CLI → Vite (significant build speed improvement)
- Vetur → Volar (better TypeScript and Vue 3 support)

### 4.3 — Final Verification
1. Run `npm run build` — must pass with zero errors, zero warnings
2. Run `npm run lint` — fix any new linting issues
3. Run the full test suite (`npm test`) — all tests must pass
4. If no automated tests exist, report this to the user and recommend manual testing of critical flows

### 4.4 — Deliver Migration Summary
Present to the user:
- Total files modified and summary of change categories
- Any known behavioral differences (e.g., `v-if`/`v-for` precedence, attribute coercion, transition class timing)
- Any remaining TODOs or items that need manual verification
- Recommendation for next steps (Composition API adoption, TypeScript, etc. — only as suggestions, not as changes)

---

## ERROR RECOVERY

If a build fails at any checkpoint:
1. Read the full error output carefully.
2. Identify which specific migration change caused the failure.
3. Fix the error in the affected files.
4. Re-run the build to confirm the fix.
5. Do NOT proceed to the next phase until the current phase builds cleanly.

If a phase causes widespread failures (>20 errors):
1. Consider reverting to the last git checkpoint.
2. Re-examine the migration guide for the specific breaking change.
3. Look for patterns in the errors — they often share a common root cause.
4. Ask the user for guidance if the errors are ambiguous.

---

## IMPORTANT NOTES

- **Options API is fine.** Vue 3 fully supports Options API. Do NOT convert components to Composition API unless the user explicitly requests it. That is a separate task, not part of this migration.
- **Fragments are free.** Vue 3 supports multi-root components. You do NOT need to add wrapper `<div>` elements, but you also don't need to remove existing ones.
- **Test after each phase, not each file.** Phase boundaries are the meaningful verification points because each phase targets a coherent set of related changes.
- **Mount behavior changed.** Vue 3 app renders INTO the container (as innerHTML), rather than replacing it. Ensure the mount target element (`#app`) doesn't contain server-rendered content that should be preserved.
- **Array watching changed.** Array mutations no longer trigger watchers by default in Vue 3. If the codebase relies on watching arrays for mutations, add `deep: true` to those watchers.
