---
title: Vite Environment Configuration
description: Configure Xeno.JS applications for Vite and understand how environment variables are read in the browser.
keywords: [Xeno.JS, Vite, Vue, environment variables, configuration]
tags: [vue, vite, configuration]
---

## Configuration in a Vite application

`XenoAppBuilder` can select the Vite configuration service when constructed with the `'vite'` environment. In a Vue application, combine it with the Pinia context as described in the [Vue Plugin guide](/docs/vue/plugin-vue/).

```ts
import { XenoAppBuilder } from '@xeno-js/core'
import { withPiniaContext } from '@xeno-js/vue'

const builder = new XenoAppBuilder(undefined, 'vite')
  .addContext(withPiniaContext())
```

`ViteConfigurationService` reads `import.meta.env`. Keys are resolved as follows:

- A key without the `VITE_` prefix is looked up with that prefix added. For example, `get('API_URL')` reads `VITE_API_URL`.
- A key that already starts with `VITE_` is used as supplied.
- `getBoolean()` accepts `true`, `false`, `1` and `0`, ignoring case and surrounding whitespace. Other values return the default.
- `getNumber()` uses JavaScript's `Number()`. A value that parses to `NaN` returns the default.
- `getEnvironment()` returns `MODE`, or `'development'` when `MODE` is not set.

**Missing variables:** starting with version 5.1.1, missing or empty values use the supplied default in `get()`, `getNumber()` and `getBoolean()`. Without a default, these methods return `undefined`. Use `getOrThrow()` for required variables; it throws if the value is missing or empty.

`VITE_` variables are embedded in the client bundle at build time. Treat them as public configuration and never store secrets in them.

With the Vite service, the default Node context module cannot be used. If no context plugin is queued, the build throws. Add a context plugin such as `withPiniaContext()` with `addContext()`.
