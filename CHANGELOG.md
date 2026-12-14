# Changelog

## [2.0.1](https://github.com/wsdjeg/cpicker.nvim/compare/v2.0.0...v2.0.1) (2026-12-14)


### Documentation

* add agent guide ([cc933f7](https://github.com/wsdjeg/cpicker.nvim/commit/cc933f77f31fb77bb5738ee4bf29418db7a03002))

## [2.0.0](https://github.com/wsdjeg/cpicker.nvim/compare/v1.1.0...v2.0.0) (2026-07-21)


### ⚠ BREAKING CHANGES

* Replace multiple commands with subcommands:
    - :CpickerCursorForeground -> :Cpicker cursor
    - :CpickerColorMix -> :Cpicker mix
    - :CpickerCursorChangeHighlight -> :Cpicker hl
    - :CpickerClearColorPatch -> :Cpicker clear

### Bug Fixes

* update release-please-action ([e5e312e](https://github.com/wsdjeg/cpicker.nvim/commit/e5e312e37f88e619f6977807a503c4c907ad039e))


### Code Refactoring

* unify all commands into single :Cpicker with subcommands ([9678ece](https://github.com/wsdjeg/cpicker.nvim/commit/9678eceeeed9a1c022f516a884b730526ddb2ef6))

## [1.1.0](https://github.com/wsdjeg/cpicker.nvim/compare/v1.0.0...v1.1.0) (2025-11-24)


### Features

* support luarocks ([3ec0a3b](https://github.com/wsdjeg/cpicker.nvim/commit/3ec0a3bf28c9cb204a0a3571741d53405667a889))


### Bug Fixes

* clear cursor_hl & cursor_hl_name ([9e2a094](https://github.com/wsdjeg/cpicker.nvim/commit/9e2a0941fc88b798a87c1bdf6db323489039fb18))
* color mix ([831edb7](https://github.com/wsdjeg/cpicker.nvim/commit/831edb74b0e9f402a31ad439d146c94d8e497e7c))

## 1.0.0 (2025-11-13)


### Features

* **cpicker:** change cursor highlight ([ad0a3c2](https://github.com/wsdjeg/cpicker.nvim/commit/ad0a3c2c2c838b62fbbb6519563b37fa46d9bb3d))
* **easing:** use easing function in notify ([db13064](https://github.com/wsdjeg/cpicker.nvim/commit/db13064aeea5c2c22e151cc9f34757731a779f16))
* **nvim-plug:** add new plugin manager ([6511da7](https://github.com/wsdjeg/cpicker.nvim/commit/6511da7cbbc9e2a94be70b05e9f92eb098050ea2))


### Bug Fixes

* clear old code ([503d801](https://github.com/wsdjeg/cpicker.nvim/commit/503d801562e47d15729b9b00ea8271cee85506d6))
* **cpicker:** init data_dir ([4f6e9b8](https://github.com/wsdjeg/cpicker.nvim/commit/4f6e9b879c0eeab869f8106be0066b133442eefc))
* **cpicker:** set wrap opt for win ([a11753b](https://github.com/wsdjeg/cpicker.nvim/commit/a11753b93dd73456e912d0c31a49bd78a5c94b10))
* format lua code ([51a9e2f](https://github.com/wsdjeg/cpicker.nvim/commit/51a9e2f2aa182f9d5d62995a6dd3deeddfafc269))
* **notify:** pcall viml notify ([25e9ddf](https://github.com/wsdjeg/cpicker.nvim/commit/25e9ddfc3000a3b780c7902a5e0a4bd2e7e5546e))
* remove spacevim api ([7d0cd29](https://github.com/wsdjeg/cpicker.nvim/commit/7d0cd29b3b30cab123a2c7bde81f3a710c9c8197))
