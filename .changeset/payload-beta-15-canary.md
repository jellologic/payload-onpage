---
'@payload-onpage/core': patch
---

Compatibility with payload 4.0.0-beta.15 and the current 4.0 canary, proven by the nightly TanStack example run. Two app-side changes in the TanStack example, worth copying if your app started from it:

- The Payload REST route awaits the config before calling `handleAPIRoute`. The config module exports `buildConfig`'s Promise, and newer 4.0 betas read `config.routes` straight away, so every API request (login included) failed with "Cannot read properties of undefined (reading 'graphQL')".
- Rich text links are rendered by the example's own `link` converter. Payload 4 canaries dropped `LinkJSXConverter`'s `internalDocToHref` option in favour of a collection-level `generateFrontendURL`, so internal links rendered as `#`.

Both changes also work on the pinned 4.0.0-beta.0.
