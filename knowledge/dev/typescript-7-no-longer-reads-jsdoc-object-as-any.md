---
tags: [typescript, jsdoc, type-checking, ox-config, javascript]
applies_to: "@iobroker/ox-config >= 0.1.0 (TypeScript 7.1)"
verified: 2026-12-31
proposed_by: "Claude Code, Opus 5.5"
---

# TypeScript 7 no longer reads JSDoc {object} as any in JavaScript adapters

After a JavaScript adapter with type checking (`checkJs`) moves to `@iobroker/ox-config`, `npm run check` can report
many errors like

    main.js(165,77): error TS2339: Property 'gpio' does not exist on type 'object'.

although the same code passed with TypeScript 5.x. They come from JSDoc annotations such as `@param data {object}` or
`@param {Object} options`.

The `tsconfig.json` that `@iobroker/create-adapter` generates for JavaScript adapters sets `"noImplicitAny": false`.
Up to TypeScript 6, JSDoc then treats `object` and `Object` as aliases for `any` (TypeScript handbook, JSDoc
Reference, "`Object -> any`, `object -> any`", turned off only with `noImplicitAny: true`). Any property access on
such a parameter was accepted.

`@iobroker/ox-config` brings TypeScript 7.1 (the Go port). Its JavaScript support is meant to work exactly as
TypeScript does (CHANGES.md of typescript-go), and this alias is gone: `{object}` is the real `object` type, which has
no properties. In ioBroker.rpi2 the same code gave no errors with TypeScript 5.9.3 and 91 errors TS2339 with 7.1.2.

Give the parameters real types instead. For a value that should stay untyped, write `{any}` or
`{Record<string, any>}` explicitly. Expect a few real type gaps to show up afterwards, e.g. an optional property
passed where a `string` is required.

## Example

```js
/**
 * @typedef {object} DhtSensor
 * @property {number} gpio GPIO number
 * @property {string} [kernelDir] set if the kernel driver serves the pin
 */

/** @param sensor {DhtSensor} */
function readSensor(sensor) {}

/** @param setting {ioBroker.AdapterConfig['gpioSettings'][number]} one row of a table in the settings */
function setupPort(setting) {}
```

## Sources

- https://github.com/microsoft/TypeScript-Website/blob/v2/packages/documentation/copy/en/javascript/JSDoc%20Reference.md
- https://github.com/microsoft/typescript-go/blob/main/CHANGES.md
- https://github.com/ioBroker/ox-config#readme
- https://github.com/ioBroker/create-adapter/blob/master/templates/tsconfig.json.ts
- https://github.com/iobroker-community-adapters/ioBroker.rpi2/commit/4f72029
