**Note**: This page follows [rfc2119](https://www.ietf.org/rfc/rfc2119.txt) definitions for words like *MUST* and *SHOULD*.

All repositories in [alicenet](https://github.com/alicenet):

# Community

- **SHOULD** be public.
- **SHOULD** be named lowercase, with hyphen breaks, `like-so`.
- **MUST** use [The MIT License](https://opensource.org/licenses/MIT).
- **SHOULD** have a Description set.
- **SHOULD** have Topics set.
- **SHOULD** have the organizational [CODE_OF_CONDUCT](https://github.com/alicenet/.github/blob/main/CODE_OF_CONDUCT.md) file.

# Development

- **SHOULD** build and test cleanly after cloning.
- **SHOULD** track code coverage with [codecov.io](https://about.codecov.io/) with a badge in the README.
- **SHOULD** provide a [DevContainer](https://code.visualstudio.com/docs/remote/containers) which has all dependencies needed to build, test and develop in the repository.
- **SHOULD** have branch protection on the `main` branch such that a code review and CI completion gates merges.
- **SHOULD** only allow for squash-merging to maintain a clean history.
- **SHOULD** have the organizational [CONTRIBUTING](https://github.com/alicenet/.github/blob/main/CONTRIBUTING.md) file.
- **SHOULD** automatically delete branches after successful merge.

# Permissions

- **MUST** have [@alicenet/core](https://github.com/orgs/alicenet/teams/core) with `Write` permissions.
- **MUST** have [@alicenet/lead](https://github.com/orgs/alicenet/teams/lead) with `Maintain` permissions.
- All contributors **MUST** have [Two-Factor Authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa).
- **SHOULD** have [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) defined with all users/groups needed for Pull Request sign-off.

# Security

- **MUST** use [Dependabot](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file) to automatically update dependencies.
- **SHOULD** utilize common linting and code formatting tools.
- **MUST** use [CodeQL](https://codeql.github.com/) to scan all repository code.
- **MUST NOT** contain checked in secrets.

# Releases

- **SHOULD** follow [SemVer](https://semver.org/) versioning.
- **SHOULD** release at the same time as all other alicenet releases with the same version.