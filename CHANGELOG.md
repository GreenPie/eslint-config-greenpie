# eslint-config-greenpie

## 17.26.0

### Minor Changes

- 7ad76e7: Update the minimum supported versions to ESLint Stylistic 6.1.1, eslint-plugin-vue 10.14.0, Oxlint 1.100.0, oxlint-tsgolint 7.1.2000 and typescript-eslint 8.77.0.
  
  - Enable [`@typescript-eslint/no-unsafe-operand`](https://typescript-eslint.io/rules/no-unsafe-operand/) to catch unsafe arithmetic, bitwise operations and comparisons involving `any`.
  - Enable [`vue/no-dollar-el`](https://eslint.vuejs.org/rules/no-dollar-el.html) because `$el` can point to a placeholder when a component has multiple root nodes.
  - Keep [`@typescript-eslint/no-unused-destructure-type-properties`](https://typescript-eslint.io/rules/no-unused-destructure-type-properties/) off because removing unused properties from parameter types can break callers.

## 17.25.0

### Minor Changes

- bcb0525: Update the minimum supported versions to ESLint 10.17.0, Oxlint 1.98.0 and typescript-eslint 8.76.0.
  
  - [`no-unused-private-class-members`](https://oxc.rs/docs/guide/usage/linter/rules/eslint/no-unused-private-class-members.html) now also reports unused class members declared with TypeScript's `private` modifier.

## 17.24.0

### Minor Changes

- e965a28: Update the minimum supported versions to ESLint Stylistic 6.1.0, Oxlint 1.97.0 and typescript-eslint 8.75.0.
  
  - Enable [`jsdoc/no-bad-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/jsdoc/no-bad-blocks) so documentation tools can recognise JSDoc blocks.
  - Enable [`jsdoc/require-asterisk-prefix`](https://oxc.rs/docs/guide/usage/linter/rules/jsdoc/require-asterisk-prefix) to use a consistent asterisk prefix in multiline JSDoc.
  - Enable [`jsdoc/require-hyphen-before-param-description`](https://oxc.rs/docs/guide/usage/linter/rules/jsdoc/require-hyphen-before-param-description) to separate parameter names from their descriptions.

## 17.23.0

### Minor Changes

- 7b321e3: Update the minimum supported versions to ESLint 10.16.0, eslint-plugin-vue 10.13.0, Oxlint 1.96.0 and oxlint-tsgolint 7.0.2009.
  
  **Enabled as errors**
  
  - [`jsdoc/require-template-description`](https://oxc.rs/docs/guide/usage/linter/rules/jsdoc/require-template-description) requires `@template` tags to explain how their type parameters are used.
  - [`vue/no-deprecated-html-elements`](https://eslint.vuejs.org/rules/no-deprecated-html-elements) catches obsolete HTML elements such as `<font>` and `<marquee>` in Vue templates.
  - [`vitest/padding-around-before-all-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-before-all-blocks), [`vitest/padding-around-before-each-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-before-each-blocks) and [`vitest/padding-around-after-each-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-after-each-blocks) separate setup and cleanup hooks with blank lines.
  - [`vitest/padding-around-describe-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-describe-blocks) separates test suites from surrounding statements with blank lines.
  - [`vitest/padding-around-expect-groups`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-expect-groups) separates assertion groups from setup and other statements with blank lines.
  
  **Explicitly off**
  
  - [`vitest/padding-around-all`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-all) combines the individual padding checks. Setting it to `off` prevents duplicate reports.

## 17.22.0

### Minor Changes

- 4097b95: Move `no-unsafe-class-instance-assignment` to Oxlint for TypeScript files. Use ESLint to run the shared type-aware rules in Vue components until Oxlint supports them there.
  
  Update the published peer requirements to Oxlint 1.95.0, oxlint-tsgolint 7.0.2008, and typescript-eslint 8.74.0.

## 17.21.0

### Minor Changes

- d43921b: Update ESLint, ESLint Stylistic, Oxlint, typescript-eslint, and oxlint-tsgolint.
  
  Replace eight deprecated Stylistic rules with list-style. Keep the existing object, type, and export limits. Require consistent list line breaks and compact empty structures.
  
  Enable no-unsafe-class-instance-assignment to reject plain objects used as class instances.

## 17.20.0

### Minor Changes

- e4c8e8d: Update oxlint to 1.93.0, typescript-eslint to 8.72.2, and eslint-plugin-vue to 10.12.1.

## 17.19.0

### Minor Changes

- 0f16d0e: Update Oxlint to 1.92.0 and oxlint-tsgolint to 7.0.2006. Refresh Vue to 3.5.45, pnpm to 12.18.0, and the dependency lockfile.

## 17.18.0

### Minor Changes

- 5bf46b5: Update the ESLint and Oxlint toolchain to ESLint 10.14.0 and Oxlint 1.91.0.

## 17.17.0

### Minor Changes

- 96329b7: Update Oxlint to 1.90.0, oxlint-tsgolint to 7.0.2005, eslint-plugin-vue to 10.12.0, and typescript-eslint to 8.72.1. Enable vue/no-content-outside-block and vue/no-define-model-default, and move no-unsafe-enum-assignment from ESLint to Oxlint.
  
  Update Node.js to 26.12.1 and pnpm to 12.15.0. Replace Execa with tinyexec in the Oxlint test helper.
  
  Keep vue/no-props-shadow explicitly disabled because it overlaps with an existing Oxlint rule and adds stricter checks for props-derived bindings.

## 17.16.1

### Patch Changes

- d17217e: Make ESLint peer dependencies optional so Oxlint-only projects do not install ESLint or its plugins. Keep these packages as development dependencies and document both installation setups.

## 17.16.0

### Minor Changes

- 40c253b: Update ESLint to 10.13.0, Oxlint to 1.89.0, and typescript-eslint to 8.72.0. Update Node.js to 26.12.0, pnpm to 12.14.0, Execa to 10.2.0, and Vitest to 5.0.5.

## 17.15.0

### Minor Changes

- 6c2bff3: Update oxlint to 1.88.0 and typescript-eslint to 8.71.2.
- 6c2bff3: Update oxlint-tsgolint to 7.0.2004 to fix type-aware diagnostics and restore line disable comments.

## 17.14.0

### Minor Changes

- 5b5afa3: Update ESLint to 10.12.0, Oxlint to 1.87.0, and typescript-eslint to 8.71.1.

## 17.13.0

### Minor Changes

- fee7532: Update pnpm to 12.6.0, Node.js to 26.10.0, Taze to 21.2.0, Vitest to 5.0.2, eslint-plugin-vue to 10.11.1, typescript-eslint to 8.71.0, and Node.js types to 26.6.3.
- fee7532: Enable no-unsafe-enum-assignment in the TypeScript ESLint config.
- d9dc168: Update Oxlint to 1.86.0 and its type-aware backend to 7.0.2003. Move no-generated-empty-object-type from ESLint to Oxlint.

## 17.12.0

### Minor Changes

- 03b5516: Update Node.js, pnpm, ESLint, Oxlint, oxlint-tsgolint, typescript-eslint, Vitest, Vue, and Node.js types.

## 17.11.0

### Minor Changes

- fae9e2c: Update the linting toolchain, test runtime, Node.js, and package manager, and enable @typescript-eslint/no-generated-empty-object-type.

## 17.10.1

### Patch Changes

- 463deb8: Keep TypeScript project service file extensions stable when linting TypeScript and Vue files.

## 17.10.0

### Minor Changes

- 7b76685: Update linting dependencies, enable vue/no-shadow-native-events, and strengthen loop condition checks.

## 17.9.0

### Minor Changes

- 924e7a8: Update Node.js, pnpm to version 12, Node.js types, Oxlint, typescript-eslint, and Vue.

## 17.8.0

### Minor Changes

- 394ef28: Update pnpm, Changesets, Node.js types, ESLint, Oxlint, and typescript-eslint.

### Patch Changes

- 394ef28: Disable duplicate typescript-eslint enforcement for no-confusing-non-null-assertion in favor of Oxlint.

## 17.7.0

### Minor Changes

- c28b80a: Update the published linting toolchain to Oxlint 1.79 and typescript-eslint 8.67.

## 17.6.0

### Minor Changes

- 367d1d5: Enable `jsdoc/no-blank-blocks` and move `one-var` to Oxlint while preserving the `never` policy.

  Update pnpm from 11.20.0 to 11.21.0, `@types/node` from 26.1.2 to 26.2.0, ESLint from 10.8.0 to 10.8.1, Oxlint from 1.77.0 to 1.78.0, Taze from 19.17.1 to 19.17.2, and Vue from 3.5.40 to 3.5.41.
