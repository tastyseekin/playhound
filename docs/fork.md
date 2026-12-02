# Fork notes (tastyseekin/playhound)

This fork follows `whatmekota/playhound` and adds its own work. Branches:

- `master`: a mirror of upstream. Only ever fast-forwarded (`git fetch upstream && git merge --ff-only upstream/master`).
- `develop`: the product. Upstream plus the fork's features. Releases are built from here.
- `feat/*`: one branch per upstream pull request, cut from `master`. Never from `develop`, so they stay clean.

## Taking an upstream release

    git fetch upstream
    git switch master && git merge --ff-only upstream/master
    git switch develop && git merge master      # rerere remembers earlier conflict fixes
    # then set the version one patch above both upstream and the fork (see below), run the gates, build

`git config rerere.enabled true` is set in this clone. Do it again in a fresh clone.

## Updates and versions

The desktop updater, the Android updater and `publish` in `desktop/build.mjs` read releases from this fork
(`tastyseekin/playhound`), not from upstream. A release here needs `latest.yml` (and `latest-linux.yml` / `latest-mac.yml`)
next to the installers.

Use plain `x.y.z` versions, no `-suffix`: the updater treats a pre-release as older than its release and does not
order two pre-releases of the same version. After each upstream merge, set `package.json` to one patch above the higher
of upstream's and the fork's version.

## Never upstream

Anything in `develop` that does not exist on a `feat/*` branch (the feed change above, this file) stays here.
