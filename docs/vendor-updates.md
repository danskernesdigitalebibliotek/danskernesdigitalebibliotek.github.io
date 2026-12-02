# Vendor updates

All DPL projects use libraries and tools maintained by third parties
(vendors). We keep them up to date continually rather than in larger
batches, and rely on automated tools to find updates and to catch
problems with them.

## Dependabot

[Dependabot](https://docs.github.com/en/code-security/getting-started/dependabot-quickstart-guide)
watches the dependencies of each project, opens pull requests for
updates and raises security alerts. Each project configures it in its
`.github/dependabot.yml`.

The rules that apply everywhere:

- Never merge an update with failing checks. Find the cause of a
  failure instead of assuming it is flaky.
- Minor and patch updates are merged automatically once every check
  is green.
- Major updates are a judgment call. The risk depends on how central
  the dependency is, whether it runs in production, and how well tests
  cover the code using it.
- An update that can't be merged yet stays open, with a comment
  explaining why.

## Project guides

The projects describe their own process in detail:

- [DPL Web: Dependabot
  triage](https://danskernesdigitalebibliotek.github.io/dpl-web/#/guides/dependabot-triage)
  covers the weekly triage of updates and security alerts for the CMS,
  the React components, the design system and Go.
