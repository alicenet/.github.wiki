**Note**: This page follows [rfc2119](https://www.ietf.org/rfc/rfc2119.txt) definitions for words like *MUST* and *SHOULD*.

All public repositories in [alicenet](https://github.com/alicenet):

- **SHOULD** be named lowercase, with hyphen breaks, `like-so`.
- **MUST** use [The MIT License](https://opensource.org/licenses/MIT).
- **SHOULD** have a Description set.
- **SHOULD** have Topics set.
- **MUST** have [@alicenet/core](https://github.com/orgs/alicenet/teams/core) with `Write` permissions.
- **MUST** have [@alicenet/lead](https://github.com/orgs/alicenet/teams/lead) with `Maintain` permissions.
- **MUST** use [Dependabot](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file) to automatically update dependencies.
- **SHOULD** track code coverage with [codecov.io](https://about.codecov.io/) with a badge in the README.
- **SHOULD** provide a [DevContainer](https://code.visualstudio.com/docs/remote/containers) which has all dependencies needed to build, test and develop in the repository.
- **SHOULD** have branch protection on the `main` branch such that a code review and CI completion gates merges.
- **SHOULD** only allow for squash-merging to maintain a clean history.
- **SHOULD** utilize common linting and code formatting tools.
- **MUST** use [CodeQL](https://codeql.github.com/) to scan all repository code.