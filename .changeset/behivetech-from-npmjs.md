---
"create-bht-component-registry": patch
---

Template: the `@behivetech` packages install from the public npm registry again, so `pnpm install` needs no GitHub token. The root `.npmrc` no longer sends the `@behivetech` scope to GitHub Packages, the lockfile points those packages at npmjs, and `create` no longer asks for `NODE_AUTH_TOKEN`. Existing registries: run `update` to take the new `.npmrc`, then `pnpm install`.
