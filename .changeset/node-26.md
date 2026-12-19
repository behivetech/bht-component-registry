---
"create-bht-component-registry": minor
---

Template: Node 26 (the current LTS) is the supported runtime. The root `package.json` now has `engines.node` `>=26` and `devEngines.runtime` for Node 26.x, a `.nvmrc` says `26` (and `update` keeps it current), CI, the release workflow and the Dockerfile run on Node 26. The CLI itself needs Node 26 or newer. Guide: Getting started.
