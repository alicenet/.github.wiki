# Version

Each repository can maintain its own version of the Go toolchain. Whatever is specified in the root `go.mod` file is considered canonical for that repository.

# Tooling

## Formatting

Go code should be formatted via [gofumpt](https://github.com/mvdan/gofumpt), a slightly more opinionated variant of `gofmt`. This can be automated for pre-commit hooks via [golangci-lint](https://golangci-lint.run/).

## Linting

Linting should be handled via [golangci-lint](https://golangci-lint.run/).

The list of linters that should be enabled is being compiled.

## Testing

Testing should be performed by the built in `go test` command. `-race` detection should be utilized and code coverage via `-covermode=atomic`. 

Reporting via [codecov.io](https://app.codecov.io/) with a badge on the `README.md` is recommended.

## Packaging

Go services should be packaged via [Docker](https://www.docker.com/) utilizing multi-stage builds and [distroless containers](https://github.com/GoogleContainerTools/distroless).

# Documentation

Documenting go code should follow [standard godoc conventions](https://go.dev/blog/godoc).

# Continuous Integration

Continuous Integration is performed with [GitHub Actions](https://github.com/features/actions).

CI should:

- Ensure code builds cleanly
- All unit tests pass
- All integration tests pass
- Check for race conditions
- Lint cleanly
- Code is formatted correctly
- All generated files are up to date

# See Also

- [[Learning Go|learning-go]]