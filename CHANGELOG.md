# CHANGELOG

## Emoji Cheatsheet
- :pencil2: doc updates
- :bug: when fixing a bug
- :rocket: when making general improvements
- :white_check_mark: when adding tests
- :arrow_up: when upgrading dependencies
- :tada: when adding new features

## Version History

### v7.35.3 - 2026-12-30
- :arrow_up: Update `@tak-ps/node-cot` from 14.61.2 to 14.69.0 (transitive dependency, resolved through `@tak-ps/etl` 11.6.0)
- :arrow_up: Update `@tak-ps/etl` to `^11.6.0` and the other dependencies to their latest versions: `esri-dump` 6.8.0, `proj4` 2.23.1, `oxlint` 1.100.0, `oxlint-tsgolint` 7.1.2000, `typescript` 7.1.2, `tsx` 4.23.18, `@types/aws-lambda` 8.10.166
- :pencil2: Update the licence notice in the README
### v7.35.2
- :arrow_up: Sync with upstream dfpc-coe/etl-arcgis v7.35.1: `@tak-ps/etl` 11.x (CloudTAK v14 requires ETL-Base v11 or higher; Output schemas are published as named schemas), TypeScript 7, OXLint instead of ESLint and the refactored `task.ts`
- :arrow_up: Use `@tak-ps/etl` `^11.4.0` and update the other dependencies within their existing ranges, which clears the `npm audit --production` findings that the deploy workflow checks
- :rocket: Keep the Lambda base image and CI on Node 24 (upstream moved to Node 26), matching the other TAK-NZ ETLs, and keep our `etl-deploy.yml` and `lint.yml` workflows instead of upstream's `ecr_etl.yml`, `release.yml` and `test.yml`
- :rocket: Keep `AGPL-3.0-only` as the `package.json` license, matching the `LICENSE` file
- :white_check_mark: Keep the `tsx` based test suite
### v7.36.0

- :arrow_up: Update Core Dependencies

### Pending Release

### v7.35.1 - 2026-11-17

- :arrow_up: Update Core Dependencies

### v7.35.0

- :arrow_up: Migrate to TS7 for blazing build times
- :arrow_up: Migrate off ESLint onto OXLint for blazing lint times
- :bug: Fix numerous small bugs in the codebase surfaced by OXLint

### v7.34.0

- :bug: Add URL Escaping to ensure query params are properly encoded

### v7.33.0

- :arrow_up: Update `@tak-ps/etl` to 11.x - Output schemas are published as named schemas, as required by CloudTAK v14

### v7.32.0

- :arrow_up: Update Core Dependencies

### v7.31.0

- :arrow_up: Update Core Dependencies

### v7.30.1

- :arrow_up: Update Core Dependencies

### v7.30.0

- :arrow_up: Update Core Dependencies

### v7.29.1


- :tada: Add `capabilities.json` manifest (validated against `@tak-ps/etl`'s `StaticCapabilitiesSchema`) describing this task's permissions, compute requirements and invocation modes, embedded in the pushed image as the `com.cloudtak.capabilities` OCI annotation via `docker buildx` in CI
- :white_check_mark: Add basic test suite (`npm test`) covering the task's static config and Incoming/Outgoing Input/Output schemas
- :arrow_up: Bump CI Node.js version to 24 in the deploy workflow to match the Lambda base image
- :arrow_up: Update ESRI-Dump to v6.6, allowing querying layers without extent info
- :arrow_up: Update `@tak-ps/etl`, eslint and typescript-eslint to latest compatible versions
- :bug: Fix `package.json` `license` field (`ISC`) to match the repository's actual `LICENSE` file (`AGPL-3.0-only`)
- :arrow_up: Update GitHub Actions to releases that run on Node.js 24, clearing the Node.js 20 deprecation warnings: `actions/checkout` v7, `actions/setup-node` v7, `aws-actions/configure-aws-credentials` v6 and `docker/setup-buildx-action` v4. `aws-actions/amazon-ecr-login` v2 already runs on Node.js 24. Not yet run in CI on these versions
- :rocket: Pin the workflow runners to `ubuntu-24.04` instead of `ubuntu-latest`, so the `ubuntu-latest` migration to Ubuntu 26 (starting October 19, 2026) does not change the build environment unannounced
- :rocket: Add a .dockerignore so .git, .github, node_modules, dist, test, docs, .agents, .env*, and markdown files are kept out of the image build context

- :bug: Pass permission validation

### v7.29.0

- :rocket: Allow querying layers without extent info

### v7.28.0

- :rocket: Add Capabilities document
- :arrow_up: Update GH Actions

### v7.27.0

- :arrow_up: Update Core Dependencies

### v7.26.0

- :arrow_up: Update ESRI-Dump

### v7.25.0

- :arrow_up: Update ESRI-Dump

### v7.24.0

- :arrow_up: Update Core Dependencies

### v7.23.0

- :arrow_up: Update Core Dependencies

### v7.22.0

- :arrow_up: Update Core Dependencies

### v7.21.0

- :arrow_up: Update Core Dependencies

### v7.20.0

- :arrow_up: Update Core Dependencies

### v7.19.0

- :arrow_up: Update Core Dependencies

### v7.18.0

- :arrow_up: Update Core Dependencies

### v7.17.0

- :arrow_up: Update Core Deps to allow Schema Failure to be handled gracefully

### v7.16.0

- :arrow_up: Update Core Deps

### v7.15.1

- :arrow_up: Update ESRIDump 

### v7.15.0

- :rocket: Add default Query Strategy

### v7.14.0

- :rocket: Add the ability to use the queryTopFeatures endpoint

### v7.13.1

- :arrow_up: Update all core deps

### v7.13.0

- :arrow_up: Update base image to node@22

### v7.12.0

- :tada: Strongly type ephemeral store

### v7.11.1

- :bug: Fix issue where `remarks` field was not updated

### v7.11.0

- :tada: Migrate to latest ETL Base

### v7.10.0

- :tada: Add continuous insert mode

### v7.9.0

- :rocket: Migrate to shared auth strategy

### v7.8.2

- :bug: Support Env Changes

### v7.8.1

- :bug: Downstream users should filter Null Island if they so desire

### v7.8.0

- :rocket: Post features to ESRI Layer

### v7.7.0

- :rocket: Post features to ESRI Layer

### v7.6.0

- :rocket: Continue to sketch outgoing config

### v7.5.0

- :rocket: Continue to sketch outgoing config

### v7.4.0

- :rocket: Update Core Deps

### v7.3.2

- :arrow_up: Update Core Deps

### v7.3.1

- :bug: Fix Syntax

### v7.3.0

- :rocket: Continue to sketch out outgoing behavior

### v7.2.1

- :bug: Fix build Error

### v7.2.0

- :rocket: Provide empty incoming-output schema if incoming is not yet configured

### v7.1.0

- :rocket: Prelim sketch of outgoing data

### v7.0.0

- :tada: Update to `CloudTAK@v6`

### v6.3.1

- :bug: Remove webhook type

### v6.3.0

- :tada: Add Capabilities endpoint

### v6.2.1

- :rocket: Add ability to specify arbitrary query params (Array)

### v6.2.0

- :rocket: Add ability to specify arbitrary query params

### v6.1.0

- :rocket: Improved auth updates

### v6.0.0

- :tada: Update to use ephemeral store

### v5.8.0

- :rocket: Ignore Features from upstream that do not have geometry

### v5.7.0

- :rocket: If not configured, return empty schema

### v5.6.0

- :arrow_up: Update ETL Base for better error responses

### v5.5.0

- :arrow_up: Use new PATCH path for Layer

### v5.4.0

- :arrow_up: Update to latest ETL to push empty features to the server

### v5.3.0

- :arrow_up: Fix date parsing issue in ESRI-Dump library

### v5.2.1

- :rocket: Remove unused imports

### v5.2.0

- :arrow_up: Use latest ETL Library
- :rocket: Drop ARCGIS_TIMEZONE in favour of generic config timezone

### v5.1.3

- :bug: Fix Lints

### v5.1.2

- :arrow_up: Use latest version of base

### v5.1.1

- :bug: Use new instance method for schema

### v5.1.0

- :rocket: Update to use new default fns

### v5.0.1

- :arrow_up: Move ESLint to devDeps

### v5.0.0

- :arrow_up: Update ETL
- :rocket: Use `.properties.metadata`

### v4.1.0

- :arrow_up: Update ETL

### v4.0.2

- :arrow_up: Update Core Deps

### v4.0.1

- :arrow_up: Update Core Deps

### v4.0.0

- :rocket: Update to latest token strategy

### v3.9.2

- :rocket: Update GH Actions

### v3.9.1

- :arrow_up: Bump ESRI-Dump Version

### v3.9.0

- :tada: Add support for local TimeZone mapping

### v3.8.0

- :rocket: ESRI-Dump will now output Dates as Strings

### v3.7.0

- :bug: Use Referer header where possible when using a token

### v3.6.2

- :tada: Attempt server auth if no portal is given but username/password are

### v3.6.1

- :bug: Look for Expires

### v3.6.0

- :rocket: Update to generic ESRI Endpoint

### v3.5.0

- :bug: Support count: 0 in Esri Query

### v3.4.0

- :tada: Add support for schema response with Token/Portal
- :rocket: Unified ESRIDump config
- :bug: Fix `ARCGIS_QUERY` Env

### v3.3.0

- :rocket: Add support for `ARCGIS_QUERY` Environment

### v3.2.0

- :rocket: UnMulti Multi Geoms

### v3.1.0

- :rocket: Add support for ARCGIS/ESRI Portals with Username/Password => Token

### v3.0.0

- :rocket: Switch to built in environment display

### v2.1.1

- :rocket: Log number of features obtained

### v2.1.0

- :bug: Set `feature.id`

### v2.0.2

- :bug: await schema call

### v2.0.1

- :bug: Remove Debug Code

### v2.0.0

- :tada: Update to ETL@2 and support output schema

### v1.4.0

- :rocket: Migrate to TypeScript
- :tada: Fully support Headers & Params

### v1.3.0

- :tada: Pass HEADERS & PARAMS to ESRIDump

### v1.2.0

- :rocket: Write to CoT endpoint

### v1.1.1

- :rocket: Move to new environment location

### v1.1.0

- :rocket: Add ESRI-Dump@2

### v1.0.0

- :tada: Initial Commit
