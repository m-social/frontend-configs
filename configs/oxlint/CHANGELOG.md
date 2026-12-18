# @m-social/oxlint-config

## 0.11.0

### Minor Changes

- [#70](https://github.com/m-social/frontend-configs/pull/70) [`fa8a7d8`](https://github.com/m-social/frontend-configs/commit/fa8a7d899bb65d279412232992dc3770f08a475d) - ✨ add `@typescript-eslint/switch-exhaustiveness-check` to the TypeScript config: a `switch` over a union has to handle every member, and a `default` branch does not count, so a member added to the union (for example, a new value in a generated API contract) fails the lint instead of falling through to `default` unnoticed

## 0.10.0

### Minor Changes

- [#68](https://github.com/m-social/frontend-configs/pull/68) [`1caabf4`](https://github.com/m-social/frontend-configs/commit/1caabf475303b5184b0ba34bd8bddbcf6dcdbd36) - ➖ remove `oxlint-tsgolint` optional peer dependency

- [#64](https://github.com/m-social/frontend-configs/pull/64) [`fe82d54`](https://github.com/m-social/frontend-configs/commit/fe82d54c18f94e8f384f4a0b140880371e216b6c) - ✨ require descriptions for Oxlint disable comments and disallow unlimited disables in the TypeScript config

- [#68](https://github.com/m-social/frontend-configs/pull/68) [`1caabf4`](https://github.com/m-social/frontend-configs/commit/1caabf475303b5184b0ba34bd8bddbcf6dcdbd36) - ✨ suggest using `tsrs` instead of `oxlint-tsgolint`

## 0.9.0

### Minor Changes

- [#55](https://github.com/m-social/frontend-configs/pull/55) [`6e5feff`](https://github.com/m-social/frontend-configs/commit/6e5feffa50505565e55242be51474922da8f26b4) - ⬆️ increase minimum versions of oxlint and tsgolint

### Patch Changes

- [#55](https://github.com/m-social/frontend-configs/pull/55) [`6e5feff`](https://github.com/m-social/frontend-configs/commit/6e5feffa50505565e55242be51474922da8f26b4) - ➖ remove unnecessary `eslint` peer dependency

## 0.8.0

### Minor Changes

- 👽️ remove `react/no-redundant-should-component-update` rule from the react config ([#46](https://github.com/m-social/frontend-configs/pull/46))

- 👽️ remove the integration configs for eslint ([#46](https://github.com/m-social/frontend-configs/pull/46))

- 👽 (react): enable the `react/no-namespace` rule to sync with the eslint-react config ([#50](https://github.com/m-social/frontend-configs/pull/50))

## 0.7.1

### Patch Changes

- 📝 update docs on using js configs with eslint ([#44](https://github.com/m-social/frontend-configs/pull/44))

## 0.7.0

### Minor Changes

- ✨ use js configs instead of json ones ([#36](https://github.com/m-social/frontend-configs/pull/36))

- ✨ add `mergeConfigs` utility for enhanced configs merging ([#36](https://github.com/m-social/frontend-configs/pull/36))

## 0.6.1

### Patch Changes

- ✨ customize some rules to allow frequently used behavior ([#34](https://github.com/m-social/frontend-configs/pull/34))

## 0.6.0

### Minor Changes

- Upgrade rule names for eslint react integration ([#31](https://github.com/m-social/frontend-configs/pull/31))

### Patch Changes

- ✨ activate the `enforceForJSX` option for the `no-unused-expressions` rule ([#32](https://github.com/m-social/frontend-configs/pull/32))

- Upgrade deps ([#31](https://github.com/m-social/frontend-configs/pull/31))

## 0.5.0

### Minor Changes

- Restructure configs and sync them with the eslint ones ([#22](https://github.com/m-social/frontend-configs/pull/22))

- Remove the type-aware config in favor of the `typeAware` option of `eslint-plugin-oxlint` ([#22](https://github.com/m-social/frontend-configs/pull/22))

- Sync config for eslint ([#22](https://github.com/m-social/frontend-configs/pull/22))

- Enable `correctness` category in configs ([#22](https://github.com/m-social/frontend-configs/pull/22))

- Use `jsonc` extension for configs ([#22](https://github.com/m-social/frontend-configs/pull/22))

### Patch Changes

- Correct the names of rules for eslint integration ([#22](https://github.com/m-social/frontend-configs/pull/22))

## 0.4.0

### Minor Changes

- ✨ enable `curly` rule ([#16](https://github.com/m-social/frontend-configs/pull/16))

## 0.3.1

### Patch Changes

- [#14](https://github.com/m-social/frontend-configs/pull/14) [`bc2a118`](https://github.com/m-social/frontend-configs/commit/bc2a118e59c234b902dbfa64eb84a7973f38866b) Thanks [@kasmacioma](https://github.com/kasmacioma)! - ✨ add new type-aware rules to eslint integration

- [#14](https://github.com/m-social/frontend-configs/pull/14) [`bc2a118`](https://github.com/m-social/frontend-configs/commit/bc2a118e59c234b902dbfa64eb84a7973f38866b) Thanks [@kasmacioma](https://github.com/kasmacioma)! - ⬆️ upgrade oxlint & oxlint-tsgolint

## 0.3.0

### Minor Changes

- [`ce3bed0`](https://github.com/m-social/frontend-configs/commit/ce3bed072124c1bf7e351c987338fa7a611689a4) Thanks [@kasmacioma](https://github.com/kasmacioma)! - Initial public release
