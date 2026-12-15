# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.9](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.8...v0.2.9) (2026-12-15)


### Bug Fixes

* build with Go 1.26.12, past GO-2026-6859 ([#85](https://github.com/LevelFourAI/levelfour-cli/issues/85)) ([5f658df](https://github.com/LevelFourAI/levelfour-cli/commit/5f658dfb00ef53731ff791ca7ace9488e32ffe5b))
* move to levelfour-go v0.9.0 ([#77](https://github.com/LevelFourAI/levelfour-cli/issues/77)) ([d99165b](https://github.com/LevelFourAI/levelfour-cli/commit/d99165b7bbfb8bc5fcf93d2a77baa0f153013540))

## [0.2.8](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.7...v0.2.8) (2026-11-10)


### Bug Fixes

* **api:** send the CLI user agent on SDK calls ([#74](https://github.com/LevelFourAI/levelfour-cli/issues/74)) ([408a100](https://github.com/LevelFourAI/levelfour-cli/commit/408a100d8404f6afecba8af60a97f4ab4cdfe7a8))

## [0.2.7](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.6...v0.2.7) (2026-11-10)


### Bug Fixes

* move to levelfour-go v0.6.0 ([#72](https://github.com/LevelFourAI/levelfour-cli/issues/72)) ([ac139b1](https://github.com/LevelFourAI/levelfour-cli/commit/ac139b127bbb2043b4fe1f35f8b8834cf1b45f74))


### Continuous Integration

* release on green and follow the SDK every week ([#67](https://github.com/LevelFourAI/levelfour-cli/issues/67)) ([df4686b](https://github.com/LevelFourAI/levelfour-cli/commit/df4686b7ffedd933055d79ebbbdc8e398d5c13b5))

## [0.2.6](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.5...v0.2.6) (2026-11-04)


### Bug Fixes

* move to levelfour-go v0.4.0 ([#65](https://github.com/LevelFourAI/levelfour-cli/issues/65)) ([16df60c](https://github.com/LevelFourAI/levelfour-cli/commit/16df60ce1d8da0e687e06097a775cc80d2a07e92))

## [0.2.5](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.4...v0.2.5) (2026-11-02)


### Features

* **tags:** apply and show a value from a key, an even split and a usage split ([#64](https://github.com/LevelFourAI/levelfour-cli/issues/64)) ([0449189](https://github.com/LevelFourAI/levelfour-cli/commit/0449189f22574d09f1929217d5b9c3b19157b0d5))


### Bug Fixes

* **license:** name the copyright holder by its legal name, LevelFour Inc. ([#62](https://github.com/LevelFourAI/levelfour-cli/issues/62)) ([ff7a323](https://github.com/LevelFourAI/levelfour-cli/commit/ff7a3234303adfe3c833e82bcfbe7e0523a584a7))

## [0.2.4](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.3...v0.2.4) (2026-10-27)


### Bug Fixes

* **estimate:** read dynamic blocks and local module inputs ([#60](https://github.com/LevelFourAI/levelfour-cli/issues/60)) ([dc819f3](https://github.com/LevelFourAI/levelfour-cli/commit/dc819f3bf8649d15b78bb426e72cf7cb7ba01918))

## [0.2.3](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.2...v0.2.3) (2026-10-27)


### Features

* **commitments:** read Azure commitments, renewals and purchase plans ([#57](https://github.com/LevelFourAI/levelfour-cli/issues/57)) ([84e6c49](https://github.com/LevelFourAI/levelfour-cli/commit/84e6c49f6ce34969ca0af7d16e53897b7258e513))


### Bug Fixes

* **estimate:** keep two calls of one module apart ([#59](https://github.com/LevelFourAI/levelfour-cli/issues/59)) ([9c734fc](https://github.com/LevelFourAI/levelfour-cli/commit/9c734fc9885247ac6f80a4420f84f91c3141c2d6))

## [0.2.2](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.1...v0.2.2) (2026-10-19)


### Bug Fixes

* **diff:** follow renamed templates and print removed resources as removed ([#54](https://github.com/LevelFourAI/levelfour-cli/issues/54)) ([776e414](https://github.com/LevelFourAI/levelfour-cli/commit/776e4140bb51044a1909cd1ed81b851b07191dda))

## [0.2.1](https://github.com/LevelFourAI/levelfour-cli/compare/v0.2.0...v0.2.1) (2026-10-19)


### Features

* **alerts:** manage cost alerts from the terminal ([#52](https://github.com/LevelFourAI/levelfour-cli/issues/52)) ([457d981](https://github.com/LevelFourAI/levelfour-cli/commit/457d9816c35bcaa7b89f0a58c6c44f9d2e3508a6))
* **estimate:** price CloudFormation templates in estimate and diff ([#51](https://github.com/LevelFourAI/levelfour-cli/issues/51)) ([59666fa](https://github.com/LevelFourAI/levelfour-cli/commit/59666fad754fb41767f156405ae5a533e414a767))


### Build

* **deps:** bump github.com/hashicorp/hcl/v2 in the go-modules group ([#46](https://github.com/LevelFourAI/levelfour-cli/issues/46)) ([9ee8a50](https://github.com/LevelFourAI/levelfour-cli/commit/9ee8a502d8aa9d5ae7003a569f05c67bf2d462b6))
* **deps:** bump google/osv-scanner-action/osv-scanner-action ([#47](https://github.com/LevelFourAI/levelfour-cli/issues/47)) ([805f061](https://github.com/LevelFourAI/levelfour-cli/commit/805f061e6c4d3ecfb61c8125fb04a98bb9fac2ef))

## [0.2.0](https://github.com/LevelFourAI/levelfour-cli/compare/v0.1.6...v0.2.0) (2026-09-20)


### ⚠ BREAKING CHANGES

* **mcp:** `l4 mcp serve` needs network access to the MCP endpoint and MCP access enabled for the organization. An organization without it gets a refusal where the local tools used to answer.

### Features

* **mcp:** serve the hosted catalog through a bridge instead of a local copy ([#43](https://github.com/LevelFourAI/levelfour-cli/issues/43)) ([8f0166f](https://github.com/LevelFourAI/levelfour-cli/commit/8f0166f1ccd42b44118a48c4dab9c31ea4dea27d))

## [0.1.6](https://github.com/LevelFourAI/levelfour-cli/compare/v0.1.5...v0.1.6) (2026-09-19)


### Refactors

* **cli:** read one commitment source for both providers ([#41](https://github.com/LevelFourAI/levelfour-cli/issues/41)) ([dc6d4fc](https://github.com/LevelFourAI/levelfour-cli/commit/dc6d4fc995d841b1d6024385e30891cd40f75f32))

## [0.1.5](https://github.com/LevelFourAI/levelfour-cli/compare/v0.1.4...v0.1.5) (2026-09-19)


### Features

* **cli:** add l4 commitments coverage ([#39](https://github.com/LevelFourAI/levelfour-cli/issues/39)) ([0a8a6c9](https://github.com/LevelFourAI/levelfour-cli/commit/0a8a6c99fa31f0c0b5ef11df0f343bde5187efea))

## [0.1.4](https://github.com/LevelFourAI/levelfour-cli/compare/v0.1.3...v0.1.4) (2026-09-19)


### Features

* **cli:** add l4 commitments for AWS and Google Cloud ([#38](https://github.com/LevelFourAI/levelfour-cli/issues/38)) ([df0df0d](https://github.com/LevelFourAI/levelfour-cli/commit/df0df0d21c48c361891194c667d3aaa33e7c3dc5))
* **cli:** add the l4 tags command group ([#34](https://github.com/LevelFourAI/levelfour-cli/issues/34)) ([c29e1b0](https://github.com/LevelFourAI/levelfour-cli/commit/c29e1b0528fa4f38a6ea318bf90e705b229b07bf))


### Build

* **deps:** bump the github-actions group across 1 directory with 2 updates ([#37](https://github.com/LevelFourAI/levelfour-cli/issues/37)) ([a75dfcc](https://github.com/LevelFourAI/levelfour-cli/commit/a75dfcc443617081de72d2bc6cb347483d701ce3))
* **deps:** bump the go-modules group with 2 updates ([#36](https://github.com/LevelFourAI/levelfour-cli/issues/36)) ([2d3056b](https://github.com/LevelFourAI/levelfour-cli/commit/2d3056b3d1cdfe35820abf66a7495e56b2510fe5))
* **deps:** bump the go-modules group with 4 updates ([#32](https://github.com/LevelFourAI/levelfour-cli/issues/32)) ([c23019a](https://github.com/LevelFourAI/levelfour-cli/commit/c23019aee98698e50a3fd410cd17e1f066f7766d))

## [0.1.3](https://github.com/LevelFourAI/levelfour-cli/compare/v0.1.2...v0.1.3) (2026-09-08)


### Features

* **recommendations:** print the status a person reads ([#23](https://github.com/LevelFourAI/levelfour-cli/issues/23)) ([9566390](https://github.com/LevelFourAI/levelfour-cli/commit/956639082b0e9c70c5b0ec2490be0f68ef2a9447))


### Bug Fixes

* **web:** open the view that exists behind --web ([#24](https://github.com/LevelFourAI/levelfour-cli/issues/24)) ([9e1bc1d](https://github.com/LevelFourAI/levelfour-cli/commit/9e1bc1d1933a0e73aefd1285ecc562537754a8a0))


### Documentation

* **readme:** add a command and global flag reference ([#29](https://github.com/LevelFourAI/levelfour-cli/issues/29)) ([dfd278e](https://github.com/LevelFourAI/levelfour-cli/commit/dfd278e413c53556991985c710507d757ec3f78d))


### Build

* **deps:** bump the github-actions group across 1 directory with 7 updates ([#15](https://github.com/LevelFourAI/levelfour-cli/issues/15)) ([b508a44](https://github.com/LevelFourAI/levelfour-cli/commit/b508a44705e10dd3d2e300c01a297dbb730dc94a))
* **deps:** bump the go-modules group across 1 directory with 6 updates ([#21](https://github.com/LevelFourAI/levelfour-cli/issues/21)) ([7aafa8a](https://github.com/LevelFourAI/levelfour-cli/commit/7aafa8a24e6cdc6926c924c87d6df12c73c7dcc3))

## [0.1.2](https://github.com/LevelFourAI/levelfour-cli/compare/v0.1.1...v0.1.2) (2026-09-07)


### Features

* **cli:** accept, reject and execute recommendations from the command line ([59ef679](https://github.com/LevelFourAI/levelfour-cli/commit/59ef679bc4f4fb9ec9173da80309cede13f38e56))
* **cli:** connect coding agents to LevelFour over MCP ([#17](https://github.com/LevelFourAI/levelfour-cli/issues/17)) ([471bfbb](https://github.com/LevelFourAI/levelfour-cli/commit/471bfbb6640eb3ed60b6d5a6950e84a0d89bf40f))


### Bug Fixes

* **cli:** derive flag help from the enum lists, and test what the tests claimed ([3e9eb35](https://github.com/LevelFourAI/levelfour-cli/commit/3e9eb3553e84657990530a0b5dbb579c7135a510))
* **cli:** honour --fail-above when output is machine readable ([#26](https://github.com/LevelFourAI/levelfour-cli/issues/26)) ([91fd28d](https://github.com/LevelFourAI/levelfour-cli/commit/91fd28d7334e2abcbf9f0fbb70d37fc883e7ef19))
* **cli:** refuse an --endpoint that cannot reach every client ([#25](https://github.com/LevelFourAI/levelfour-cli/issues/25)) ([5f5b9fa](https://github.com/LevelFourAI/levelfour-cli/commit/5f5b9fa103cb61b81078b1bbd807af25af9c3202))


### Documentation

* **cli:** use a synthetic recommendation id in examples and fixtures ([5ba43a3](https://github.com/LevelFourAI/levelfour-cli/commit/5ba43a3a624b1b01101694380991f3453a5d0d72))
* correct the public-facing docs and close the fixture leak path ([#27](https://github.com/LevelFourAI/levelfour-cli/issues/27)) ([0957baf](https://github.com/LevelFourAI/levelfour-cli/commit/0957baf575df740281e8b96c461a5980ddf1f3b6))


### Continuous Integration

* raise go and deps past advisories, pin action tags exactly ([4cf4821](https://github.com/LevelFourAI/levelfour-cli/commit/4cf482114b1d6b8a9bccc510e2f1726ffc01740e))

## [0.1.1](https://github.com/LevelFourAI/levelfour-cli/compare/v0.1.0...v0.1.1) (2026-05-30)


### Features

* **ci:** add Release Please for zero-touch versioned releases ([#3](https://github.com/LevelFourAI/levelfour-cli/issues/3)) ([deda00d](https://github.com/LevelFourAI/levelfour-cli/commit/deda00dc56e71ccf7485e93667ce47f071dd4471))


### Build

* **deps:** bump googleapis/release-please-action ([#6](https://github.com/LevelFourAI/levelfour-cli/issues/6)) ([249f07f](https://github.com/LevelFourAI/levelfour-cli/commit/249f07fdea2e468438b1369c25009996daabb2d7))
* **deps:** bump the github-actions group with 5 updates ([#1](https://github.com/LevelFourAI/levelfour-cli/issues/1)) ([7ebe3ea](https://github.com/LevelFourAI/levelfour-cli/commit/7ebe3ea915569417fc4fb8de1d9bbc353db57059))
* **deps:** bump the go-modules group with 9 updates ([#2](https://github.com/LevelFourAI/levelfour-cli/issues/2)) ([bce1b4a](https://github.com/LevelFourAI/levelfour-cli/commit/bce1b4a1e4c2f2e3bf9890bc7f1080466634012d))

## [0.1.0](https://github.com/LevelFourAI/levelfour-cli/releases/tag/v0.1.0) (2026-05-27)

Initial public release of the LevelFour CLI.

### Commands

* `l4 costs`: summary, breakdown, daily, monthly aggregates, and filter discovery.
* `l4 recommendations`: paginated list and full-detail view of cost-optimization recommendations, with a 3-tab interactive TUI.
* `l4 integrations`: list connected cloud providers.
* `l4 status`: API health and account evaluation status.
* `l4 whoami`: identity and organization context.
* `l4 estimate`: parse Terraform files locally and estimate monthly cloud costs before resources are created.
* `l4 diff`: cost delta between current Terraform and a git baseline (or saved snapshot).
* `l4 export`: structured exports (CSV, JSON) of costs and recommendations.
* `l4 api`: authenticated raw API access for scripting.
* `l4 auth login | logout | status`: browser-based device-code authentication; OS keychain storage.
* `l4 config get | set | list`: persistent settings (default provider, output format, etc.).
* `l4 completion bash | zsh | fish | powershell`: shell completion.
* `l4 telemetry enable | disable | status`: opt-in Sentry crash telemetry with stack-trace scrubbing.

### Features

* Two interchangeable binaries shipped per release: `levelfour` (long form) and `l4` (short).
* Output formats: table, JSON (`--json`), jq filter (`--jq`), Go template (`--template`), CSV (`--csv`).
* Stable exit codes for scripting (`0` success, `2` issues found, `4` auth required, `130` interrupted).
* Powered by the official [LevelFour Go SDK](https://github.com/LevelFourAI/levelfour-go) `v0.1.0`.
* Authentication via the `LEVELFOUR_TOKEN` env var, `--token` flag, or OS keychain.
* Opt-in crash telemetry with PII scrubbing (home paths, AWS keys, token env vars, HTTP headers).
* CI guardrail patterns: `l4 estimate --fail-above` and `l4 diff --fail-above` for cost-threshold gates.
