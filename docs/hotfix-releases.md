# Hotfix releases

Sometimes a release can't wait for [the regular release
process](release-process.md), typically for critical security updates
or bug fixes. A hotfix release contains only the needed changes, not
everything that has happened on `develop` since the last release.

## Create the hotfix release

Hotfixes to a release are made on a branch named after it, with `x`
as patch number: hotfixes to `2026.18.0` go on `2026.18.x`. Create the
branch from the release's tag and push it, unless an earlier hotfix
already did. The release doesn't have to be the latest one.

Apply the changes to the hotfix branch, preferably by pull requests
against it. Hotfixes can span several versions, need several changes
and be urgent, so pull requests aren't required. Every change must
also be on `develop`, or have an open pull request against it.

Then [create the release](release-process.md#create-the-release) the
regular way, except:

- Skip the pull request against `main`.
- Increase the patch number of the version, e.g. `2026.18.1`.
- Select the hotfix branch as target, not `main`.

Release notes are mostly empty when changes went in without pull
requests, so add a few words about what the hotfix fixes.

## Deploy the release

Deploy and announce the release like a regular release, from
[Deploy to staging](release-process.md#deploy-to-staging) and on.
