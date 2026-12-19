# create-bht-component-registry

## 0.8.0

### Minor Changes

- 7f0d816: Template: the class-name helper is shared, not copied into every package. Components list `@behivetech/bht-class-names` as a `workspace:^` dependency (the generator and the example packages do) and the shared tsup config bundles nothing, so each build imports one copy; `pnpm release` turns `workspace:^` into a normal range. The template publishes the helper to GitHub Packages for now. `create` and `update` keep your copy of `packages/class-names` workspace-only (`"private": true`, no `publishConfig`), so it links and is never published from your repo. The root `.npmrc` is back, pointing the `@behivetech` scope at GitHub Packages (temporary, until npm publishing returns): installing needs a token with `read:packages`, which goes in your user-level `~/.npmrc` as `//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}` (pnpm 11 ignores a credential that expands an environment variable in a project `.npmrc`), and in CI the repository secret `PACKAGES_READ_TOKEN`. The CI lockfile check now allows npmjs and GitHub Packages and refuses any other registry. The Dockerfile takes the token as the build secret `npm_token`. Guide: Getting started, Adopting, Publishing, Deploy, Testing and CI, FAQ, Env. Existing registries: add `"@behivetech/bht-class-names": "workspace:^"` to each component's `dependencies` (and drop `@bht-component-registry/class-names` from `devDependencies`), change the import to `@behivetech/bht-class-names`, then `update`.
- e085a81: Template: Node 26 (the current LTS) is the supported runtime. The root `package.json` now has `engines.node` `>=26` and `devEngines.runtime` for Node 26.x, a `.nvmrc` says `26` (and `update` keeps it current), CI, the release workflow and the Dockerfile run on Node 26. The CLI itself needs Node 26 or newer. Guide: Getting started.
- 7f0d816: Template: a page loads only what it renders. Live examples used to boot every sandbox frame with the whole registry in scope, which got iPhone WebKit to kill long component pages; now a frame loads the packages its program names, runs the program with sucrase directly (no react-live), and unmounts when it is far off screen. Catalog tiles are rendered to static markup at build time (a tile's first example must render on the server, or the tile shows "No preview"). The live example, its editor and the code highlighter load only on pages and clicks that need them, and `CodeBlock` highlights at build time. The generated `registry-scope.ts` is now lazy loaders plus an export index. New e2e specs hold it: `sandbox-chunks.spec.ts`, `js-budget.spec.ts` and a WebKit project (`component-pages.webkit.spec.ts`; CI now installs WebKit). The new specs are in `rewriteScope`. Generated packages declare `"sideEffects"` (`["**/*.css"]` for a component, `false` for a hook or util); `registry/**` is yours, so add it to your existing packages. Guide: Components, Testing and CI.
- 2c6b8db: Template: one modifier shape in every stylesheet, and a check for it. Inside `&--modifier` there are two kinds of block: `&.Root { … }` for the root's own properties and `.Root { &__child { … } }` for the children the modifier changes; never `&--modifier &__child` or a declaration directly in the modifier. The docs app and the example components are converted (nothing renders differently). `pnpm check:scss` (`scripts/check-scss-conventions.mjs`, part of `pnpm verify`) checks the shape and "one stylesheet per component" on every `.module.scss`; your own `registry/**` stylesheets are checked too, so convert them or the check fails. Guide: Components ("Modifiers in the stylesheet", "One stylesheet per component"), Standards, Contributing, and a new FAQ entry on why this registry rather than another component framework.
- 7f0d816: The docs site's address can come from the environment. The optional variable `BHT_DOCS_SITE_URL` (an absolute `https://` URL, trailing slash ignored) overrides `registry.config.json#site.url` for the `homepage` and `Docs:` line `pnpm release` gives each published package, so a fork or a staging deploy sets its own address without editing the config. Unset means the config value, as before; an invalid value fails the release, naming the variable, before any file changes. `scripts/lib/site-url.mjs` is the one reader (`siteUrl`, `docsUrl`), with unit tests run by the new `pnpm test:scripts` (part of `pnpm verify`); `release.yml` passes the repository variable of the same name. `update` brings all of it, since `scripts/**` and the workflow are template-owned.

### Patch Changes

- 6008af0: Template: the `@behivetech` packages install from the public npm registry again, so `pnpm install` needs no GitHub token. The root `.npmrc` no longer sends the `@behivetech` scope to GitHub Packages, the lockfile points those packages at npmjs, and `create` no longer asks for `NODE_AUTH_TOKEN`. Existing registries: run `update` to take the new `.npmrc`, then `pnpm install`.

## 0.7.0

### Minor Changes

- 857f0a4: Two more owner-owned folders the template never touches: `branding/` (logo, icons, fonts named from `registry.config.json#site`) and `docs-history/` (per-version docs snapshots written by `pnpm version-packages`). Three more template-only paths that never reach a created registry: the example scope's seeded history (`docs-history/example/**`), the e2e spec that reads it, and the template's `.github/CODEOWNERS`. The CLI's config types know the new `site.*` keys (`logoDark`, `favicon`, `icons`, `themeColor`, `headerTheme`, `theme`, `fonts`, `hero`) and the `docs` object (`history`, `themeBuilder`); unknown keys still pass through. The help banner and the template's own text spell the brand BEhive Tech.

## 0.6.0

### Minor Changes

- e523a44: Template: a published package now says what it is and where its docs are, from the places that already hold that. `pnpm release` runs the new `scripts/prepare-publish.mjs` before `changeset publish` and restores the files after: `package.json#description` comes from the README's first paragraph, and with the new optional `registry.config.json#site.url` set, `package.json#homepage` and a `Docs: <url>` line in the README point at the package's page on the docs site rather than the repository. Nothing is stored twice in git. The README conventions now say not to hand-write a props table, since the Props tab is generated. Guide: Components, Scopes, Publishing.

## 0.5.1

### Patch Changes

- c6b2b15: Template: the docs site's `@behivetech` chrome installs from the public npm registry again: the root `.npmrc`, the CI read-token steps and the guard's exception are gone, and `pnpm install` needs no token. `update` removes the `.npmrc` from registries created with 0.5.0. The publishing guide now says when to add a trusted publisher so it does not expire.

## 0.5.0

### Minor Changes

- b65c449: Template: the docs site's chrome is the published `@behivetech` components — Button, Card, Badge, Table, TextField, EmptyState and HeroBanner, with `@behivetech/cms.base-styles` as the token sheet — instead of local copies under `apps/docs/src/ui/`. A fix to a component now reaches the site by bumping a version in `apps/docs/package.json`. For now the scope installs from GitHub Packages (root `.npmrc`, template-owned), which needs a token with `read:packages` locally and the secret `PACKAGES_READ_TOKEN` in CI; the switch to the public registry removes that line and nothing else. Getting started and the FAQ say so.

## 0.4.3

### Patch Changes

- 5949845: Template: with no publish method configured (neither the `NPM_TRUSTED_PUBLISHING` variable nor the `NPM_TOKEN` secret), the release workflow still versions, so pending changesets still become a "Version Packages" pull request; only publishing is skipped, with a notice. Before, the whole step was skipped and no release PR appeared either, which the guide did not say.

## 0.4.2

### Patch Changes

- c5f453b: Template: a configured `site.primaryColor` no longer breaks the dark scheme. The site used the light scheme's colour as the dark primary and left the dark label on it, about 2:1 with the default colour, and the same colour as link and outlined-button text on dark surfaces, under 3:1. The dark scheme now derives a lighter primary and a dark label from the configured colour in OKLCH (6:1 or better on each other, 8:1 on the surfaces); without a configured colour the sheet's own pair applies as before. The Scopes guide says which colour to pick, and the e2e suite measures the contrast in both schemes.

## 0.4.1

### Patch Changes

- 669e359: Template: `ALLOWED_DEV_ORIGINS=<host,...> pnpm dev` opens the dev server by LAN address or from another device. Next refuses dev resources from hosts it was not told about, so such a page loaded but never hydrated and showed no live examples; the guide's Getting started and FAQ pages say so.

## 0.4.0

### Minor Changes

- 55711bd: Template: compositions are now examples. A component's live examples live in `<name>.example.tsx` (the generators write that), the site's tab and route are **Examples** (`/examples`), and the guide, seeds and tooling use the word throughout. The old `*.composition.tsx` name is still read, with a build-time warning naming the file, so a registry can take this update first and rename at leisure; template 0.5 stops reading it.
- 9ef1ae5: Template: a scope can name the class prefix its components use. `registry/<scope>/scope.json` takes `"classPrefix": "BHT"` and `pnpm gen component` puts it on every new component's root class (`BHT__Button`, `.BHT__Button { &__label {} }`). Without it the prefix is the scope in CONSTANT_CASE, as before, so existing registries are unaffected. Set it before a scope's first component so the whole scope shares one prefix.

## 0.3.0

### Minor Changes

- d61ffb4: Template: two new guide pages — The expanded version (what it adds, that it runs on your infrastructure with standard unchanged underneath, and that it is set up through Behive Tech consulting) and Terms (as-is, no warranty, limitation of liability, your responsibilities, third-party terms, privacy), also shipped as TERMS.md. The footer links Terms while the page exists; the "hosted" wording and the default "Hosted & expanded version" link are gone.
- 7e32883: Template: public and private packages side by side. `registry.config.json#privateRegistry` names where private packages go (GitHub Packages, Verdaccio, …); `pnpm gen component` asks for a visibility and writes the matching `publishConfig`; the Changelog tab looks each package up on its own registry; private packages carry a Private badge; the release workflow adds the private registry's token (`PRIVATE_REGISTRY_TOKEN`, or the job's `GITHUB_TOKEN` for GitHub Packages). A package's registry is permanent after its first release: `pnpm check:publish` (in `verify` and CI) refuses a change.
- f792e08: Template: hooks and utilities are first-class packages. `pnpm gen hook` and `pnpm gen util` scaffold them (categories `hooks` and `utils`, in new registries' defaults); the docgen reads every exported function's signature, `@param`, `@returns` and `@example` with the TypeScript compiler and shows them on the component page (hooks also get live examples from their compositions); `docs.json` carries them too. New guide page: Hooks and utilities, with the JSDoc convention.
- 4872c20: Template: a Docs section on the site. Every Markdown file under `docs/` is a page (frontmatter: title, description, section, order; a folder is a section), listed in the header and a sidebar, with relative `.md` links resolved and ```jsx live fences running as examples. The site reads the template's guide (`apps/docs/default-docs/`, replaced by `update`) and your `docs/` (never touched) as one tree: a file under `docs/` at the same relative path replaces the default page, and `hidden: true` in its frontmatter removes it — so making a guide page yours is a copy, with no bookkeeping. New registries start with their own Using this registry, Contributing and Standards pages under `docs/`.
- 2dd5f59: Template: generators are now plop. `pnpm gen` lists every generator; `pnpm gen component` (or `pnpm gen component <scope> <category> <name>` to skip the prompts) replaces `pnpm gen --args …`. New `doc` generator writes a Markdown page into `docs/` from a preset, and `pnpm gen generator` writes a commented skeleton into `generators/<name>/`. Both folders are yours: `update` never touches them. The template's own guide moved from `docs/` to `apps/docs/default-docs/guide/` (owned with the app), and a file at the same relative path under `docs/` replaces the default page. `CLAUDE.md` and a new `.github/copilot-instructions.md` tell AI assistants to scaffold with the generators rather than by hand; the Generators guide says how to give the same rule to any other assistant. Prompts show examples, where the result lands, and how to fix an invalid answer.
- 5faa6d3: Template: live examples run in an isolated preview frame (`/sandbox`). A modal, drawer or toast now opens inside its own preview instead of over the docs page; previews size to their content, can be expanded, and open on their own in a new tab with any edits kept. A package can opt out of its catalog thumbnail with `registry.preview.thumbnail: false`.
- df2f200: Template: `@bht-component-registry/env` now carries everything a component package builds, lints, type-checks and tests with. The Vitest config and setup (jest-dom matchers, jsdom stubs) moved into it — the root `vitest.config.ts` is a one-line re-export and is template-owned — and the `*.module.scss` typings come from the env's tsconfig, so generated packages no longer carry a `global.d.ts`. New guide page: The env package.
- 7e2b771: Template: design links. A component's `package.json` can declare `registry.design: [{ label, url }]` (the generator asks for a Figma URL); the site gains a Design tab with a card per link, Figma links optionally embedded (`site.embedDesigns`, off by default), and `site.design` links the design-system file from the tokens page. New guide page: Design links.
- cb39e3d: Template: a hook's or utility's parameter table has a Default column, like a component's props table. The docgen records a parameter's initializer as written (`initial = false` → `false`) in `docs.json` (`defaultValue`, null when there is none).

### Patch Changes

- 4445c71: Template: the Terms page and `TERMS.md` are now a short plain-language notice grounded in the MIT licence, the way open-source component libraries present theirs — what the licence means here, what is yours, third-party services, trademarks, privacy, and that consulting and the expanded version are under a separate agreement. Every package carries `"license": "MIT"`, and the component, hook and util generators write it into new packages (change it to your own licence if you like).
- 4735c5d: Template: the docs site's own components and routes now name every class through `getClassName` with BEM names, the way registry components do — a root class per component, `__child` elements, `--modifier` variants, one stylesheet per component with no selectors into another's. The convention is written down in the Standards seed page, the Components guide, `CLAUDE.md` and the Copilot instructions. No visual change.
- dd40cb9: Template: README snippets that call hooks at the top level and then render a multi-line element now run in the live preview. The setup/JSX split happened at the last line opening a tag — the closing tag of a multi-line element — so the opening tags stayed in the setup region and react-live got invalid code. It now splits at the first.

## 0.2.1

### Patch Changes

- d9ea91c: Template: the release workflow publishes with npm trusted publishing by default (repository variable `NPM_TRUSTED_PUBLISHING=true`), with `NPM_TOKEN` as the fallback, and private packages are hidden from `pnpm changeset` and never versioned.

## 0.2.0

### Minor Changes

- 0a11740: The template no longer uses a task runner. `update` now owns `scripts/**` (the `pnpm gen` generator and its templates) and removes `turbo.json` and `turbo/generators/**` from repos created from pre-release templates.

### Patch Changes

- 661a0af: `create` and `update` download the template from the tag `changeset publish` creates for this package (`create-bht-component-registry@<version>`), so a release needs no separate `v<version>` tag.
