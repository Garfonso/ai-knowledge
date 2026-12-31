---
tags: [typescript, tsconfig, ox-config, commonjs, esm]
applies_to: "typescript >= 7.0, @iobroker/ox-config >= 0.1.0"
verified: 2026-12-31
proposed_by: "Claude Code, Opus 5"
---

# TypeScript 7: moduleResolution node10 is gone, CommonJS stays

`@iobroker/ox-config` brings TypeScript 7.1. An adapter whose `tsconfig.json` sets the classic module resolution then fails the type check before a single type error is reported:

    error TS5108: Option 'moduleResolution=node10' has been removed. Please remove it from your configuration.

`node10` is the current name of `"moduleResolution": "node"`, so the message names an option the file does not contain literally. TypeScript 6 deprecated it, TypeScript 7 removed it; the remaining values are `node16`, `nodenext` and `bundler`.

The error reads as if the adapter had to become an ES module. It does not. An adapter that js-controller runs directly from `.ts` must even stay CommonJS: js-controller executes a `.ts` adapter only as CommonJS, because Node.js refuses its native type stripping for files under `node_modules`, where an installed adapter lives. For an adapter that is compiled to JavaScript, this reason does not apply.

What to do instead, for an adapter that keeps `module`/`moduleResolution` in `tsconfig.json`:

- **Delete both overrides** if the config extends `@tsconfig/node22`. That base already sets `"module": "nodenext"` and `"moduleResolution": "node16"`, which is what a Node.js project wants. This is the shortest fix.
- Or set `"module": "node18"` with `"moduleResolution": "nodenext"` to pin the emit.

Either way the package stays CommonJS as long as `package.json` has **no** `"type": "module"`. `nodenext` then resolves the `.ts` files with `require()` semantics, so **relative imports keep working without a `.js` extension** and the output stays CommonJS. Only a package that declares itself an ES module needs the extensions. An adapter that runs directly from `.ts` has to avoid that configuration.

Checked in an adapter that js-controller runs from source: `tsc --noEmit` with TypeScript 7.1.2 reports 0 errors with the new settings and `TS5108` with the old ones, TypeScript 5.9 accepts the same config, and `npm run test:integration` passes with js-controller 8.0.3-alpha.5 - the only test that loads the adapter the way production does, from `node_modules` through the loader of js-controller.

## Example

    // tsconfig.json
    {
        "extends": "@tsconfig/node22/tsconfig.json",
        "compilerOptions": {
            "noEmit": true,
            // The package is CommonJS (no "type": "module"), so nodenext resolves
            // the .ts files with require() semantics: no .js extensions needed.
            "module": "node18",
            "moduleResolution": "nodenext"
        }
    }

TypeScript 7.1 also rejects `baseUrl`, and it has no classic compiler API, so `ts-node` cannot work with it - use `tsx` as the mocha loader (`"require": ["tsx/cjs"]`).

## Sources

- https://github.com/microsoft/TypeScript/issues/62200
- https://www.typescriptlang.org/tsconfig/moduleResolution.html
- https://github.com/ioBroker/ox-config/blob/4f0dc4638f95cff339d8b187e83d2796e8093e7f/README.md
- https://github.com/tsconfig/bases/blob/4dc2ad8519c1ff7e46056047b5930bfb6b937e1e/bases/node22.json
- https://github.com/ioBroker/ioBroker.js-controller/blob/e30a39b0d905b5310f1e909e55eb69173713d4ce/README.md
- https://nodejs.org/api/typescript.html
- https://github.com/Garfonso/ioBroker.bluetti-ble/pull/23
