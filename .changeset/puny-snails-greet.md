---
"eslint-config-greenpie": minor
---

Update the minimum supported versions to ESLint 10.16.0, eslint-plugin-vue 10.13.0, Oxlint 1.96.0 and oxlint-tsgolint 7.0.2009.

**Enabled as errors**

- [`jsdoc/require-template-description`](https://oxc.rs/docs/guide/usage/linter/rules/jsdoc/require-template-description) requires `@template` tags to explain how their type parameters are used.
- [`vue/no-deprecated-html-elements`](https://eslint.vuejs.org/rules/no-deprecated-html-elements) catches obsolete HTML elements such as `<font>` and `<marquee>` in Vue templates.
- [`vitest/padding-around-before-all-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-before-all-blocks), [`vitest/padding-around-before-each-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-before-each-blocks) and [`vitest/padding-around-after-each-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-after-each-blocks) separate setup and cleanup hooks with blank lines.
- [`vitest/padding-around-describe-blocks`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-describe-blocks) separates test suites from surrounding statements with blank lines.
- [`vitest/padding-around-expect-groups`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-expect-groups) separates assertion groups from setup and other statements with blank lines.

**Explicitly off**

- [`vitest/padding-around-all`](https://oxc.rs/docs/guide/usage/linter/rules/vitest/padding-around-all) combines the individual padding checks. Setting it to `off` prevents duplicate reports.
