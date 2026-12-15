---
paths:
  - "**/*.{ts,tsx,mts,cts}"
  - "**/eslint.config.*"
  - "**/tsdown.config.*"
---

# TypeScript

- Explicit, strict types. Never `any` — use `unknown` plus narrowing when the type genuinely isn't known.
- Import zod as a namespace — `import * as z from 'zod'` (`import type * as z` for type-only) — never `import { z }` or a default import. esbuild can't tree-shake the named form, and Turbopack ships every zod locale to the client unless all client-reachable imports are namespace imports.
- Namespace imports alone don't keep the locales out. Runtime `z.core.*` (e.g. `instanceof z.core.$ZodError`) or `z.locales.*` access and `import { da } from 'zod/locales'` pull in all of them. Use `import * as core from 'zod/v4/core'`, and `import da from 'zod/v4/locales/da.js'` with `z.config(da())`. Type-only `z.core.$ZodType` is fine. Enforce it with an ESLint `no-restricted-syntax` rule.
- A library built with tsdown/rolldown needs `outputOptions: { minifyInternalExports: false }`: a minified shared-chunk export that happens to share its name with the chunk's zod binding makes Turbopack bundle the whole zod namespace into consumers. To check a Next app, `grep -rl 'Ungültig' .next/static/chunks` should find nothing.
- Always validate data at a runtime boundary — user input, other systems, integrations, the database, env, parsed files — with zod. A hand-written type on unvalidated data is a lie the compiler can't catch; parse it so the type is earned.
- Derive types from the zod schema with `z.infer` rather than declaring the schema and the type separately — one source of truth, no drift.
- Name a schema exactly like the type it defines — `const User = z.object(…)` with `interface User extends z.infer<typeof User> {}` — never `userSchema`. The schema is the type's runtime form, and TS keeps values and types apart. Schemas without a matching type are PascalCase too (`ServerEnv`).
- For object schemas, infer to an interface — `interface User extends z.infer<typeof User> {}` — not a type alias. Better error messages, and it stays declaration-mergeable/extendable. Falls back to a type alias where TS won't let an interface extend the inferred type — unions, intersections (`.and()`), index signatures, `z.record`.
- In new code, model failure in the return type — a union or discriminated union (e.g. `{ ok: true, value } | { ok: false, error }`), or zod's `safeParse` — rather than throwing. Errors then show up in the types and the compiler forces the caller to handle them, instead of hiding in a `throw` no signature mentions. In a codebase that already throws, match it — one consistent convention beats a better one applied halfway.
- Put `satisfies <Type>` on object literals you assemble and return, push or pass on — every arm of a `match`, an early return, a task event — even when the signature already declares the type. It checks each literal against its own type, so an excess or misspelled property fails at that spot instead of passing as part of a wider union. For a discriminated union, satisfy the specific member (name each member as its own interface), not the whole union.
