# Renovate reproduction: lock file maintenance stays pending with `constraints.npm: "<12"`

With `minimumReleaseAgePackageManagerSync`, Renovate should skip the minimum release age check for lock file maintenance when npm enforces the age itself.
Here npm does: the `.npmrc` sets `min-release-age=7`, and Renovate installs the newest npm below v12, which is v11.10.0 or later and supports `min-release-age`.

## Current behavior

The lock file maintenance PR keeps the `renovate/stability-days` status check on pending ("Updates have not met minimum release age requirement").
Renovate only accepts an npm constraint which as a whole is within `>=11.10.0`, and `<12` also allows older npm versions.

## Expected behavior

The `renovate/stability-days` check passes, because the npm version Renovate installs for `<12` enforces `min-release-age`.

## Setup

- `renovate.json`: `constraints.npm: "<12"`, `minimumReleaseAge: "7 days"`, `minimumReleaseAgePackageManagerSync: true`, lock file maintenance enabled
- `.npmrc`: `min-release-age=7`
- `package-lock.json`: locks `tinyexec` 1.4.0 for `^1.0.0`, so lock file maintenance has an update
