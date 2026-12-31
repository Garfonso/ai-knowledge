---
tags: [ox-config, oxlint, typescript, type-check, jsdoc, migration]
applies_to: "@iobroker/ox-config >= 0.1.0"
verified: 2026-12-31
proposed_by: "Claude Code, Opus 5.5"
---

# After moving to ox-config, tsc 7.1 and oxlint report new findings

When an adapter written in JavaScript with JSDoc types moves from `@iobroker/eslint-config` to `@iobroker/ox-config`, the first runs can report new findings although the code did not change:

1. `npm run check` (`tsc --noEmit`) reports new type errors.
2. `oxlint` reports errors in the generated `lib/adapter-config.d.ts`.

**Why the type errors appear.** `@iobroker/ox-config` has `typescript: ~7.1.2` as a peer dependency, and its migration guide removes the adapter's own `typescript` devDependency. The unchanged `check` script then runs `tsc` 7.1 instead of the TypeScript 5.x the adapter used before. The two typical cases below are new only for adapters with `"noImplicitAny": false` in `tsconfig.json`, which is what the JavaScript template of `@iobroker/create-adapter` sets: with this option the old versions treated such loose types as `any`, TypeScript 7.1 does not.

A typical case is a callback parameter typed as `object`. Every property access inside it fails with `Property 'data' does not exist on type 'object'`. Give the parameter and the return value their real types. Where the caller only has a wider type, cast at the call site. Another case is `let states = undefined;` followed later by `states = {};`. This fails with `Type '{}' is not assignable to type 'undefined'`. Annotate the variable, or build the object in a typed local constant first.

How the two cases depend on `noImplicitAny`, checked in a minimal project with `strict` and `"module": "nodenext"`:

| Case | `noImplicitAny` | 5.9.3 and 6.0.3 | 7.1.2 |
|---|---|---|---|
| property of a parameter typed as `object` | `false` | no error | TS2339 |
| property of a parameter typed as `object` | `true` | TS2339 | TS2339 |
| `let states = undefined;`, later `states = {};` | `false` | no error | TS2322 |
| `let states = undefined;`, later `states = {};` | `true` | no error | no error |

So an adapter that already used `"noImplicitAny": true` gets neither of these two as a new error.

**Why oxlint reports adapter-config.d.ts.** The ESLint config of the adapter creator ignores `**/adapter-config.d.ts`, the default patterns of ox-config do not. oxlint then reports `typescript(consistent-type-imports)` and `typescript(no-empty-object-type)` for the generated file. Add the pattern to `ignorePatterns` and keep the default ones with `...config.ignorePatterns` (needs ox-config 0.1.1 or newer), see [Ignored files](https://github.com/ioBroker/ox-config#ignored-files) in the README.

Run `npm run check` and `npm run lint` right after the migration, so these findings are not mistaken for regressions of later changes.

## Example

```js
// before: fails with TypeScript 7.1
/** @property {(data: object) => ioBroker.StateValue} [parse] */

// after
/** @property {(data: import('./protocol').Message) => ioBroker.StateValue | undefined} [parse] */

// call site, where `data` has a wider type
value = def.parse(/** @type {import('./lib/protocol').Message} */ (data));
```

```ts
// oxlint.config.mts
import config from '@iobroker/ox-config';

export default {
    ...config,
    ignorePatterns: [...config.ignorePatterns, '/admin/', '/test/', '/*.config.*', '**/adapter-config.d.ts'],
};
```

## Sources

- https://github.com/ioBroker/ox-config/blob/4f0dc4638f95cff339d8b187e83d2796e8093e7f/package.json
- https://github.com/ioBroker/ox-config/blob/161a68f293d0c89cb2eccffa936d53068593755c/README.md
- https://github.com/ioBroker/create-adapter/blob/19e2890c254becae6ee56673a0b8deab967972f3/templates/eslint.config.mjs.ts#L30
- https://github.com/ioBroker/create-adapter/blob/19e2890c254becae6ee56673a0b8deab967972f3/templates/tsconfig.json.ts
- https://github.com/iobroker-community-adapters/ioBroker.cec2/commit/8372005c3d49739bc8508c119f353264f1804053
- https://github.com/iobroker-community-adapters/ioBroker.cec2/commit/83ba92f90ac330a6b65dfb629bfb2f982c03045d
