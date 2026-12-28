---
eslint-config-greenpie: minor
---

Update the minimum supported versions to ESLint Stylistic 6.1.1, eslint-plugin-vue 10.14.0, Oxlint 1.100.0, oxlint-tsgolint 7.1.2000 and typescript-eslint 8.77.0.

- Enable [`@typescript-eslint/no-unsafe-operand`](https://typescript-eslint.io/rules/no-unsafe-operand/) to catch unsafe arithmetic, bitwise operations and comparisons involving `any`.
- Enable [`vue/no-dollar-el`](https://eslint.vuejs.org/rules/no-dollar-el.html) because `$el` can point to a placeholder when a component has multiple root nodes.
- Keep [`@typescript-eslint/no-unused-destructure-type-properties`](https://typescript-eslint.io/rules/no-unused-destructure-type-properties/) off because removing unused properties from parameter types can break callers.
