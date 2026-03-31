# Angular Upgrade: Breaking Changes Documentation

## Upgrade Summary

| Item | Before | After |
|---|---|---|
| Angular | 16.2.1 | 21.2.6 |
| Angular Material | 16.2.1 | 21.2.4 |
| Angular CDK | 16.2.1 | 21.2.4 |
| TypeScript | 4.9.5 | 5.9.3 |
| RxJS | 6.x | 7.8.2 |
| zone.js | 0.13.x | 0.15.x |
| ESLint | 8.x | 9.x |
| @angular-eslint | 16.x | 21.3.1 |
| @typescript-eslint | 6.x | 8.x |
| Angular CLI | 16.2.0 | 21.2.5 |
| Build System | Webpack (`browser` builder) | esbuild (`application` builder) |

---

## Breaking Changes Applied

### 1. Build System: `browser` → `application` Builder (Angular 17+)

**What changed:** The Angular CLI default builder switched from `@angular-devkit/build-angular:browser` (Webpack-based) to `@angular-devkit/build-angular:application` (esbuild-based). This is significantly faster but has different configuration options.

**Files affected:** `angular.json`

**Changes made:**
- `builder` changed from `browser` to `application`
- `main` option renamed to `browser`
- `polyfills` changed from file path (`src/polyfills.ts`) to an array of package names (`["zone.js"]`)
- `browserTarget` renamed to `buildTarget` in serve/extract-i18n configs
- Removed Webpack-specific options: `vendorChunk`, `buildOptimizer`, `namedChunks`
- Added `development` configuration with explicit `optimization: false`, `sourceMap: true`
- Asset configuration changed from string shorthand to object format with `glob`, `input`, `output`

---

### 2. `polyfills.ts` File Removed (Angular 17+)

**What changed:** The standalone `src/polyfills.ts` file is no longer used. Polyfills are now configured as an array in `angular.json` under the `polyfills` option.

**Files affected:** `src/polyfills.ts` (deleted), `angular.json`, `src/tsconfig.app.json`, `src/tsconfig.spec.json`

**Changes made:**
- Deleted `src/polyfills.ts`
- Polyfills in `angular.json` build options: `["zone.js"]`
- Polyfills in `angular.json` test options: `["zone.js", "zone.js/testing"]`
- Removed `polyfills.ts` from `files` array in `tsconfig.app.json` and `tsconfig.spec.json`

---

### 3. `test.ts` File Removed (Angular 17+)

**What changed:** The `src/test.ts` test bootstrapping file is no longer needed. The Angular Karma builder now handles test environment initialization internally.

**Files affected:** `src/test.ts` (deleted), `angular.json`, `src/tsconfig.spec.json`

**Changes made:**
- Deleted `src/test.ts`
- Removed `main` option from test configuration in `angular.json`
- Removed `test.ts` from `files` array in `tsconfig.spec.json`

---

### 4. `enableProdMode()` Removed (Angular 18+)

**What changed:** `enableProdMode()` from `@angular/core` is no longer needed. Production mode is now determined automatically based on the build configuration.

**Files affected:** `src/main.ts`

**Changes made:**
- Removed `import { enableProdMode } from '@angular/core'`
- Removed `import { environment } from './environments/environment'`
- Removed the `if (environment.production) { enableProdMode(); }` block

---

### 5. `HttpClientModule` Deprecated → `provideHttpClient()` (Angular 18+)

**What changed:** The `HttpClientModule` NgModule was deprecated and replaced with the `provideHttpClient()` function, which is added to the `providers` array.

**Files affected:** `src/app/app.module.ts`

**Changes made:**
- Replaced `import {HttpClientModule} from '@angular/common/http'` with `import {provideHttpClient} from '@angular/common/http'`
- Moved from `imports: [HttpClientModule]` to `providers: [provideHttpClient()]`

---

### 6. `BrowserAnimationsModule` Deprecated → `provideAnimations()` (Angular 18+)

**What changed:** The `BrowserAnimationsModule` was deprecated in favor of the `provideAnimations()` function.

**Files affected:** `src/app/app.module.ts`

**Changes made:**
- Replaced `import {BrowserAnimationsModule} from '@angular/platform-browser/animations'` with `import {provideAnimations} from '@angular/platform-browser/animations'`
- Moved from `imports: [BrowserAnimationsModule]` to `providers: [provideAnimations()]`

---

### 7. Standalone Components Default (Angular 19+)

**What changed:** Starting in Angular 19, all components, directives, and pipes are standalone by default. Components declared in NgModules must explicitly set `standalone: false`.

**Files affected:** All `*.component.ts` files, `src/app/testing/router-stubs.ts`

**Changes made:**
- Added `standalone: false` to all 23 `@Component()` decorators
- Added `standalone: false` to the `@Directive()` decorator in `RouterLinkStubDirective`

---

### 8. `styleUrls` → `styleUrl` (Angular 17+)

**What changed:** For components with a single stylesheet, the `styleUrls` array was replaced with `styleUrl` (singular string).

**Files affected:** All 22 component `.ts` files with CSS

**Changes made:**
- Replaced `styleUrls: ['./component-name.component.css']` with `styleUrl: './component-name.component.css'`

---

### 9. Module Resolution: `node` → `bundler` (Angular 17+)

**What changed:** Angular packages now use the `exports` field in `package.json` for subpath exports (e.g., `@angular/common/http`). TypeScript's `node` module resolution doesn't support this field — `bundler` resolution is required.

**Files affected:** `tsconfig.json`

**Changes made:**
- Changed `"moduleResolution": "node"` to `"moduleResolution": "bundler"`
- Updated `"module"` from `"es2020"` to `"ES2022"`
- Updated `"lib"` from `["es2017", "dom"]` to `["ES2022", "dom"]`
- Added `"esModuleInterop": true` and `"allowSyntheticDefaultImports": true`
- Removed `"emitDecoratorMetadata": true` and `"experimentalDecorators": true` (not needed with modern Angular)

---

### 10. `import * as moment` → Default Import (Angular 17+ / esbuild)

**What changed:** The esbuild-based builder handles ES modules differently. The namespace import `import * as moment from 'moment'` must be changed to a default import.

**Files affected:**
- `src/app/visits/visit-add/visit-add.component.ts`
- `src/app/visits/visit-edit/visit-edit.component.ts`
- `src/app/pets/pet-add/pet-add.component.ts`
- `src/app/pets/pet-edit/pet-edit.component.ts`

**Changes made:**
- Changed `import * as moment from 'moment'` to `import moment from 'moment'`

---

### 11. RxJS 6 → 7: `throwError()` Signature Change

**What changed:** In RxJS 7, `throwError(value)` is deprecated. The new signature requires a factory function: `throwError(() => value)`.

**Files affected:** `src/app/error.service.ts`

**Changes made:**
- Changed `return throwError(message)` to `return throwError(() => message)`

---

### 12. Protractor Removed (Deprecated since Angular 12)

**What changed:** Protractor was deprecated in Angular 12 and fully removed. The e2e testing framework is no longer included.

**Files affected:** `protractor.conf.js` (deleted), `e2e/` directory (deleted), `angular.json`

**Changes made:**
- Deleted `protractor.conf.js`
- Deleted `e2e/` directory (including `app.e2e-spec.ts`, `app.po.ts`, `tsconfig.e2e.json`, `.eslintrc.json`)
- Removed `spring-petclinic-angular-e2e` project from `angular.json`
- Removed `e2e` script from `package.json`
- Removed `e2e/tsconfig.json` reference from `.eslintrc.json` parserOptions

---

### 13. Karma Coverage Reporter Change

**What changed:** `karma-coverage-istanbul-reporter` was deprecated in favor of the built-in `karma-coverage` package.

**Files affected:** `karma.conf.js`, `package.json`

**Changes made:**
- Replaced `karma-coverage-istanbul-reporter` with `karma-coverage` in `package.json`
- Updated `karma.conf.js` plugin from `require('karma-coverage-istanbul-reporter')` to `require('karma-coverage')`
- Changed `coverageIstanbulReporter` config to `coverageReporter` config
- Removed duplicate `browsers` declaration in karma config

---

### 14. Bootstrap 3 Glyphicons SVG Conflict with esbuild Builder

**What changed:** Bootstrap 3 references `glyphicons-halflings-regular.svg` from two different paths (`fonts/` and `dist/fonts/`). The esbuild-based `application` builder fails when two output files share the same path with different contents.

**Files affected:** `angular.json`, `src/assets/bootstrap/bootstrap.css` (new)

**Changes made:**
- Copied Bootstrap CSS to `src/assets/bootstrap/bootstrap.css` with the duplicate SVG font reference stripped
- Updated `angular.json` to reference the local copy instead of `node_modules/bootstrap/dist/css/bootstrap.css`

---

### 15. ESLint Configuration Updates

**What changed:** Multiple ESLint-related changes:
- ESLint upgraded from 8.x to 9.x
- `@typescript-eslint` upgraded from 6.x to 8.x
- `@angular-eslint` upgraded from 16.x to 21.x
- `@typescript-eslint/quotes` rule removed (no longer available in typescript-eslint 8.x)
- New rules added by angular-eslint 21: `prefer-standalone`, `prefer-inject`, `template/prefer-control-flow`

**Files affected:** `.eslintrc.json`, `package.json`

**Changes made:**
- Removed `@typescript-eslint/quotes` rule and corresponding `quotes: off` override
- Removed `"createDefaultProgram": true` from parserOptions (deprecated)
- Removed `e2e/tsconfig.json` from parserOptions project list
- Disabled `@angular-eslint/prefer-inject` (project uses constructor injection)
- Disabled `@angular-eslint/prefer-standalone` (project uses NgModule architecture)
- Disabled `@angular-eslint/template/prefer-control-flow` (project uses structural directives)
- Removed deprecated packages: `codelyzer`, `eslint-config-prettier`, `eslint-plugin-prettier`, `protractor`, `source-map-explorer`, `ts-node`, `jasmine-spec-reporter`, `@types/jasminewd2`

---

### 16. Dependency Removals

The following packages were removed as they are no longer needed:

| Package | Reason |
|---|---|
| `codelyzer` | Deprecated; replaced by `@angular-eslint` |
| `eslint-config-prettier` | Not needed with new ESLint configuration |
| `eslint-plugin-prettier` | Not needed with new ESLint configuration |
| `protractor` | Deprecated; removed from Angular ecosystem |
| `source-map-explorer` | Dev utility, not required for build |
| `ts-node` | Not needed with current build tooling |
| `jasmine-spec-reporter` | Not needed with updated Karma configuration |
| `@types/jasminewd2` | Protractor types, no longer needed |
| `karma-coverage-istanbul-reporter` | Replaced by `karma-coverage` |

---

### 17. TypeScript 4.9 → 5.9

**What changed:** Angular 21 requires TypeScript >=5.9.0. This is a major version jump with many new features and stricter defaults.

**Key changes:**
- Decorator metadata emission is now handled natively (removed `emitDecoratorMetadata` and `experimentalDecorators` from tsconfig)
- `"module": "ES2022"` and `"moduleResolution": "bundler"` are the recommended settings
- Type-checking is stricter by default
