---
name: ant-design
description: Decision guide for antd 6.x, Ant Design Pro 5/ProComponents, and Ant Design X v2 with bundled offline references. Use for component selection, theming/tokens, SSR, a11y, performance, routing/access/CRUD, and AI/chat UI patterns.
---

# Ant Design

## S - Scope

- Target: `antd@^6` + React 18-19, with `ant-design-pro@^5` / `@ant-design/pro-components` and `@ant-design/x@^2` when needed.
- Focus: decision guidance only; no end-user tutorials.
- Source policy: official docs only; no undocumented APIs or internal `.ant-*` coupling.
- Bundled references provide offline props, examples, tokens, semantic slots, migration notes, and design resources. Load on demand, not upfront.

### Default assumptions

- Language: TypeScript.
- Styling: tokens first, then `classNames`/`styles`; avoid global overrides.
- Provider: one root `ConfigProvider` unless strict isolation is required.

### Mandatory rules

- Map component names to official route slugs (lowercase kebab-case, e.g. `TreeSelect -> tree-select`, `Button -> button`), then request docs in this order (CN first, EN fallback):
  1. `https://ant.design/components/{slug}-cn.md`
  2. `https://ant.design/components/{slug}.md`
- Use only documented antd/Pro/X APIs.
- Do not invent props/events/component names.
- Do not rely on internal DOM or `.ant-*` selectors.
- Theme priority: global tokens -> component tokens -> alias tokens -> `classNames`/`styles`.

## P - Process

### 1) Classify

- Identify layer: core antd, Pro, or X.
- Confirm version, rendering mode (CSR/SSR/streaming), and data scale.
- Note whether the task is component selection, CRUD scaffolding, theming, migration, or style customization.

### 2) Gather minimum docs

- Load only the specific reference file needed for the current question:

| Reference | When to use |
| --- | --- |
| `references/llms.txt` | Quick component index with EN/CN doc links and per-component semantic page links; use first to find the right page |
| `references/llms-full.txt` | Full API docs for 73 components — props, examples, tokens, migration notes; search inside it, avoid loading the whole file |
| `references/components-semantic.md` | Bundled offline semantic slot names (70 components) for `classNames`/`styles` customization; do not turn into `.ant-*` coupling. For per-component online semantic docs, use the Semantic links in `llms.txt` |
| `references/design-resources.md` | Figma, Sketch, XD kits and broader design materials |

### 3) Decide

- Provider baseline: CSR -> `ConfigProvider`; SSR -> `ConfigProvider` + `StyleProvider`.
- Theming baseline: global tokens -> component tokens -> `classNames`/`styles` -> custom CSS as last resort.
- Core antd: start with the simplest documented component; keep forms, tables, filters, pagination, and upload state explicit; use stable `rowKey`; disable local filtering when using remote search.
- Pro: keep route config, menu visibility, access checks consistent with backend authorization; prefer schema-driven tables and forms.
- X: design stop/retry/loading/error states before polishing visuals; keep tool rendering deterministic from structured message data.

## O - Output

- Short decision rationale (1-3 sentences).
- Minimal provider/theming strategy.
- Concrete SSR/a11y/perf checks.
- For Pro: route/menu/access and CRUD schema direction.
- For X: message/tool schema and streaming state direction.
- Point to the exact bundled reference file when more detail is needed.

## Regression checklist

- [ ] One root `ConfigProvider`; SSR style order/hydration verified.
- [ ] Tokens first; no broad global `.ant-*` overrides.
- [ ] Table has stable `rowKey`; sort/filter/pagination entry is unified.
- [ ] Select remote mode disables local filter when using remote search.
- [ ] Upload controlled/uncontrolled mode is explicit with failure/retry path.
- [ ] Pro route/menu/access remain consistent with backend enforcement.
- [ ] X streaming supports stop/retry and deterministic tool rendering.
