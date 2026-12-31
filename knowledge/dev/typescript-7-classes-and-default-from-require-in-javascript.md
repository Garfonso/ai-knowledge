---
tags: [typescript, jsdoc, commonjs, type-checking, ox-config, javascript, axios]
applies_to: "typescript >= 7.1, @iobroker/ox-config >= 0.1.0"
verified: 2026-12-31
proposed_by: "Claude Code, Opus 5.6"
---

# TypeScript 7: classes and .default from require() fail the type check in JavaScript adapters

A JavaScript adapter with type checking (`checkJs`) that moves to `@iobroker/ox-config` runs `tsc` 7.1 instead of 5.x. Two common patterns with `require()` then fail in `npm run check`, although the code did not change and still works at runtime.

**A class loaded with `require()` is no longer a type in JSDoc.** This happens when the module exports the class in an object literal, `module.exports = { MyApi }`:

    error TS2749: 'MyApi' refers to a value, but is being used as a type here. Did you mean 'typeof MyApi'?

`import('./lib/api').MyApi` in the JSDoc does not help, it fails with `TS2694: Namespace ... has no exported member 'MyApi'`. TypeScript 7 no longer resolves values as types in JSDoc (CHANGES.md of typescript-go), and an entry of an object literal is only a value. The hint in the message is misleading: `typeof MyApi` is the class itself, not an instance of it.

Either of these works:

- Write `InstanceType<typeof MyApi>` in the JSDoc. Nothing else has to change.
- Export with `module.exports.MyApi = MyApi;`. Then `{MyApi}` stays valid everywhere. Do this for all exports of the file: next to a `module.exports = { ... }` it fails with TS2309.

A module that exports only the class (`module.exports = MyApi;`) is not affected.

**`require('axios').default` is unknown.** The error is `TS2551: Property 'default' does not exist on type 'AxiosStatic'. Did you mean 'defaults'?`. Do not follow that hint either: `defaults` is the default configuration of axios. Use `require('axios')`. At runtime it is the same object, `require('axios') === require('axios').default`. With TypeScript 5.9 and `"moduleResolution": "node"` it was the other way round: there `.default` was needed. So change this line together with the update, not before it.

Checked with a minimal project, `strict`, `"noImplicitAny": false`, `"module": "nodenext"` and axios 1.22.0: TypeScript 5.9.3 and 6.0.3 accept both patterns, 7.1.2 reports the errors above. The module settings are not the cause.

## Example

```js
// lib/api.js
class MyApi {
    getHeader() {
        return 'token';
    }
}
module.exports = { MyApi };
```

```js
// main.js
const axios = require('axios'); // before: require('axios').default
const { MyApi } = require('./lib/api');

/**
 * @param {InstanceType<typeof MyApi>} api before: {MyApi}
 * @param {string} url request URL
 */
function request(api, url) {
    return axios.get(url, { headers: { Authorization: api.getHeader() } });
}
```

## Sources

- https://github.com/microsoft/typescript-go/blob/072f7f720064d1b1f9cff0cd1c53f7c8fee2b9be/CHANGES.md
- https://github.com/axios/axios/blob/v1.22.0/index.d.cts
- https://github.com/ioBroker/ox-config#readme
- https://github.com/iobroker-community-adapters/ioBroker.solaredge/commit/3a0ba960c8c083036627dc7fb88a4e050c86bb0a
