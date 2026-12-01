# Release process

The library sites are released from
[dpl-web](https://github.com/danskernesdigitalebibliotek/dpl-web)
every other week:

1. **Tuesday in even weeks:** the development team creates the
   release, deploys it to staging and announces it to DDF.
2. DDF tests and approves the release on staging.
3. The development team prepares the deployment pull request and
   hands it to the platform team.
4. **Thursday:** the platform team deploys the release to production.

Fixes that can't wait for the next release go out as [hotfix
releases](hotfix-releases.md).

## Create the release

1. [Create a pull request from `develop` against
   `main`](https://github.com/danskernesdigitalebibliotek/dpl-web/compare/main...develop).
2. Wait for the GitHub Actions checks to pass, and merge the pull
   request.
3. [Create a new
   release](https://github.com/danskernesdigitalebibliotek/dpl-web/releases/new):
   1. Click "Select tag" => "Create new tag", and enter the version
      (see [Versions](#versions)), e.g. `2026.48.0`.
   2. Select `main` as target.
   3. Click "Generate release notes" to fill out the title and
      description.
   4. Ensure that "Set as the latest release" is selected, and publish
      the release.
4. The release builds in about 10 minutes. Follow it in [the actions
   tab](https://github.com/danskernesdigitalebibliotek/dpl-web/actions).
   When it's done, it's on [the releases
   page](https://github.com/danskernesdigitalebibliotek/dpl-web/releases).

### Versions

Versions are `YEAR.WEEK.PATCH`: the year and week number of the
Tuesday the release is created, without leading zeroes, and a patch
number starting at `0`. Increase the patch number when the release has
to be created again, for instance if packaging failed, and for
[hotfix releases](hotfix-releases.md).

## Update Jira

On the [DDF Jira
board](https://reload.atlassian.net/jira/software/c/projects/DDF/boards/835):

1. Rename the `UPCOMING` release to the version.
2. Mark it as released.
3. Create a new unreleased `UPCOMING` release, if it isn't created
   automatically.

## Deploy to staging

Deploy the release to staging by following the [platform
runbook](https://danskernesdigitalebibliotek.github.io/dpl-platform/#/runbooks/how-release-a-new-version-for-approval-testing).
This requires access to Azure.

## Announce the release

Create a topic in the `#DDF+` Zulip channel named after the release,
e.g. `Release 2026.48.0`, with:

- A link to the release on staging.
- A link to the release report of the Jira release, which DDF uses
  for the release notes.
- A mention of the people at DDF testing the release.

See [Release
2026.48.0](https://reload.zulipchat.com/#narrow/channel/419623-DDF.2B/topic/Release.202026.2E48.2E0/near/643313206)
for an example.

## Approval and the deployment pull request

DDF announces in the topic when they have tested and approved the
release.

The development team then makes the deployment pull request, as
described in the [pull request part of the release
runbook](https://danskernesdigitalebibliotek.github.io/dpl-platform/#/runbooks/weekly-release?id=procedure-make-the-release-pull-request),
and hands it to the platform team on Wednesday, so they can deploy
early on Thursday.

## Deploy to production

The platform team usually deploys to production, but the development
team sometimes does it. Follow the
[runbook](https://danskernesdigitalebibliotek.github.io/dpl-platform/#/runbooks/weekly-release?id=procedure-release-the-approved-release).

The deployment takes a while, so post updates in the release topic to
keep DDF in the loop:

- Who's doing what.
- When they start, with status updates along the way.
- What they're doing (deploying sites, redeploying failed deploys,
  syncing moduletest sites).
- When they're interrupted, and when they carry on.
- When it's done.
