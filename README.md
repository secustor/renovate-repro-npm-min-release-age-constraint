# Renovate reproduction: the npm release age check ignores `.nvmrc`

Branch `nvmrc-node-18` of this repository adds an `.nvmrc` with Node 18 to the `main` setup.

With `minimumReleaseAgePackageManagerSync`, Renovate may only skip the minimum release age check for lock file maintenance when the npm which it installs enforces the age.
Here it does not: npm 11 requires Node `^20.17.0 || >=22.9.0`, so for Node 18 Renovate installs npm 10, which ignores `min-release-age`.

## Behavior with renovatebot/renovate#48942 alone

The `renovate/stability-days` check passes, as the status check cannot read the `.nvmrc`, assumes the latest Node and counts npm 11.
Lock file maintenance then runs npm 10, which installs versions younger than 7 days.

## Expected behavior

The `renovate/stability-days` check stays pending, because Renovate reads the `.nvmrc` at extraction and resolves npm 10 for Node 18.

## Setup

- `renovate.json`: `constraints.npm: "<12"`, `minimumReleaseAge: "7 days"`, `minimumReleaseAgePackageManagerSync: true`, lock file maintenance enabled
- `.npmrc`: `min-release-age=7`
- `.nvmrc`: `18`
- `package-lock.json`: locks `tinyexec` 1.4.0 for `^1.0.0`, so lock file maintenance has an update
