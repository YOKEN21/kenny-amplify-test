# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

```bash
npm install            # Install dependencies (required first)
npm start              # Dev server at http://localhost:4200
npm run build          # Production build → dist/amplify-angular-template/
npm run watch          # Build in watch mode
npm test               # Run tests (Karma + Jasmine + Chrome)
```

No dedicated linter is configured. Code quality relies on TypeScript strict mode and EditorConfig.

## Architecture

This is an **Angular 17 + AWS Amplify Gen 2** full-stack application.

### Frontend (`src/`)
- **Angular 17 standalone components** (no NgModules) — components declare `standalone: true` and import dependencies directly
- Bootstrap in `main.ts` → app config in `app.config.ts` → root component in `app.component.ts`
- Amplify is configured in the root component via `Amplify.configure()` using generated `amplify_outputs.json`
- Routes defined in `app.routes.ts`

### Backend (`amplify/`)
- **Auth** (`amplify/auth/resource.ts`): Cognito email-based authentication
- **Data** (`amplify/data/resource.ts`): AppSync GraphQL API with DynamoDB, schema-first design using `a.schema()` builder
- Backend entry point: `amplify/backend.ts`
- Authorization: public API key mode by default

### Amplify Data Pattern
Components use `generateClient<Schema>()` from `aws-amplify/data` and subscribe to data with `observeQuery()` returning RxJS observables.

## TypeScript Configuration
- Strict mode with `noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `noImplicitReturns`, `noFallthroughCasesInSwitch`
- Angular strict templates and strict injection parameters enabled
- Target: ES2022

## Conventions
- 2-space indentation, UTF-8, single quotes for TypeScript (see `.editorconfig`)
- File naming: `{name}.component.ts`, `{name}.component.html`, `{name}.component.css`, `{name}.component.spec.ts`
