# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Angular 17.3 single-page application (standalone components, no NgModules). Located in `my-angular-app/`.

## Commands

All commands must be run from the `my-angular-app/` directory.

- **Dev server:** `ng serve` (serves at http://localhost:4200 with live reload)
- **Build:** `ng build` (production by default, output to `dist/my-angular-app/`)
- **Build (dev):** `ng build --configuration development`
- **Run all tests:** `ng test` (Karma + Jasmine, launches Chrome)
- **Run tests once (CI):** `ng test --no-watch --browsers=ChromeHeadless`
- **Generate component:** `ng generate component <name>`
- **Generate service:** `ng generate service <name>`

## Architecture

- **Standalone components** — no NgModules. Components use `standalone: true` and import dependencies directly.
- **Bootstrap:** `src/main.ts` bootstraps `AppComponent` with `appConfig` (defined in `src/app/app.config.ts`).
- **Routing:** Configured via `provideRouter(routes)` in `app.config.ts`. Routes are defined in `src/app/app.routes.ts` (currently empty).
- **Component prefix:** `app` (enforced in `angular.json`).
- **TypeScript:** Strict mode enabled with additional strictness flags (`noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `noImplicitReturns`, `noFallthroughCasesInSwitch`).
- **Angular compiler:** Strict templates, strict injection parameters, strict input access modifiers.
- **Test files:** Co-located with source as `*.spec.ts`. Tests use `TestBed` with standalone component imports.
