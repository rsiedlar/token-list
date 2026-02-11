# CLAUDE.md

This file provides guidance for AI assistants working with the `@solana/spl-token-registry` codebase.

## Project Overview

This is the **Solana SPL Token Registry** — a legacy (archived/EOL) registry of Solana SPL token metadata. It provides:

- A large JSON token list (`src/tokens/solana.tokenlist.json`, ~185k lines) containing token addresses, names, symbols, decimals, logos, tags, and extensions
- A TypeScript/JavaScript SDK (`src/lib/tokenlist.ts`) for resolving and filtering tokens
- A Go-based automerge system (`automerge/`) that validated and auto-merged token addition PRs
- Token logo assets stored under `assets/mainnet/<token_address>/`

The npm package is `@solana/spl-token-registry`. New token metadata is now managed via Metaplex Fungible Token Metadata.

## Repository Structure

```
src/
  index.ts                          # Barrel export
  lib/
    tokenlist.ts                    # Core SDK: enums, interfaces, strategies, classes
    tokenlist.spec.ts               # AVA unit tests
  tokens/
    solana.tokenlist.json           # The token list data (~185k lines)
automerge/
  automerge.go                      # Go automerge logic (923 lines)
  auth/auth.go                      # GitHub App authentication
  parser/parser.go                  # Lenient JSON token parser
  parser/types.go                   # Go type definitions
  schema.cue                        # CUE schema for token validation
assets/mainnet/<address>/           # Token logo images (~11k+ directories)
```

## Build & Development Commands

| Command | Description |
|---|---|
| `npm run build` | Build both CommonJS and ESM outputs (parallel) |
| `npm run build:main` | Build CommonJS to `dist/main/` via `tsc -p tsconfig.json` |
| `npm run build:module` | Build ESM to `dist/module/` via `tsc -p tsconfig.module.json` |
| `npm test` | Build then run all tests (lint + prettier + unit) |
| `npm run test:unit` | Run AVA unit tests with nyc coverage |
| `npm run test:lint` | Run ESLint checks |
| `npm run test:prettier` | Check Prettier formatting |
| `npm run fix` | Auto-fix lint and formatting issues |
| `npm run fix:lint` | Auto-fix ESLint issues |
| `npm run fix:prettier` | Auto-fix Prettier formatting |
| `npm run cov` | Generate HTML + LCOV coverage reports |

### Schema Validation (requires `cue` CLI and Go)

```bash
./validate.sh
# Runs: cue vet src/tokens/solana.tokenlist.json automerge/schema.cue -d '#Tokenlist'
```

## Testing

- **Framework:** AVA (`ava@^3.12.1`)
- **Coverage:** nyc (Istanbul) with 100% line/function/branch requirement
- **Test file:** `src/lib/tokenlist.spec.ts`
- **Config:** AVA configured in `package.json` under `"ava"` key — `failFast: true`, `timeout: 60s`
- **Path rewriting:** Tests compile from `src/` and run from `dist/main/` (configured via `rewritePaths`)
- **Run tests:** `npm run test:unit` (just unit tests) or `npm test` (full build + all checks)

Tests cover: tag filtering, chain filtering, exclusion, object immutability, error handling for invalid slugs, JSON validity, and duplicate address detection.

## TypeScript Configuration

- **Target:** ES2017 (CommonJS build), ESNext (ESM build)
- **Strict mode:** Enabled with `noUnusedLocals`, `noUnusedParameters`, `noImplicitReturns`, `noFallthroughCasesInSwitch`
- **Module resolution:** Node
- **Outputs:** `dist/main/` (CommonJS with declarations) and `dist/module/` (ESM)

## Code Style & Conventions

### Formatting
- **Prettier:** Single quotes enabled (`"singleQuote": true` in package.json)
- **Indentation:** 2 spaces for TypeScript/JSON; tabs for Go files
- **Line endings:** LF
- **Max line length:** 80 characters (except markdown)
- **Final newline:** Required

### Linting (ESLint)
- Parser: `@typescript-eslint/parser`
- Extends: `eslint:recommended`, `plugin:@typescript-eslint/recommended`, `plugin:import/typescript`, `prettier`
- **Import ordering:** Alphabetical with newlines between groups (enforced by `import/order` rule)
- **Sort imports:** Case-insensitive, declaration sort ignored
- `@typescript-eslint/explicit-module-boundary-types` is disabled

### TypeScript Patterns
- Arrow function class methods (`resolve = () => { ... }`)
- Readonly interface properties for immutability
- Class-based design: `TokenListProvider`, `TokenListContainer`
- Strategy pattern for token list resolution (GitHub, CDN, Solana, Static)
- Immutable filtering — filter methods return new `TokenListContainer` instances
- Barrel export via `src/index.ts`
- Async/await for network operations with fallback to static data

### Go Patterns (automerge/)
- Tab indentation, 4-space tab width
- Standard Go error handling patterns
- In-memory git operations via `go-git`
- CUE schema validation for structured data

## Key Types and APIs

### Enums
- `ENV`: `MainnetBeta = 101`, `Testnet = 102`, `Devnet = 103`
- `Strategy`: `GitHub`, `Static`, `Solana`, `CDN`

### Core Interfaces
- `TokenInfo`: `chainId`, `address`, `name`, `decimals`, `symbol`, `logoURI?`, `tags?`, `extensions?`
- `TokenExtensions`: 15+ optional fields (website, twitter, coingeckoId, etc.)
- `TokenList`: `name`, `logoURI`, `tags`, `timestamp`, `tokens[]`

### Core Classes
- `TokenListProvider.resolve(strategy?)` — returns `Promise<TokenListContainer>`
- `TokenListContainer` — chainable filter/exclude methods: `filterByChainId()`, `filterByTag()`, `excludeByChainId()`, `excludeByTag()`, `filterByClusterSlug()`, `getList()`

## Dependencies

- **Runtime:** `cross-fetch@3.0.6` (fetch polyfill for Node.js)
- **Dev:** TypeScript 4.x, ESLint 7.x, Prettier 2.x, AVA 3.x, nyc, standard-version, npm-run-all

## CI/CD Workflows (.github/workflows/)

- **build.yml:** PR validation — Node 12 + Go 1.17.3, runs tests + CUE schema validation
- **main.yml:** Push to main — builds, tests, publishes to npm, bumps patch version, purges CDN
- **automerge_new.yml:** Hourly cron — runs Go automerge binary to process open PRs
- **release.yml:** Tag-based GitHub release creation

## Important Notes

- The token list JSON file is very large (~185k lines). Avoid reading it in full; use targeted searches when needed.
- Asset directories under `assets/mainnet/` number 11k+. Logo files must be PNG, JPG, or SVG and under 200KB.
- The CUE schema (`automerge/schema.cue`) defines strict validation rules including address format (Base58), name/symbol patterns, and extension URL formats.
- The repository uses `standard-version` for semantic versioning with conventional commits (`cz-conventional-changelog`).
- Node engine requirement: `>=10`. CI uses Node 12.
