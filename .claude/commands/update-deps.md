# Update Dependencies Command

Check and update all Go module dependencies to their latest versions.

## Check for Updates

If `go` isn't installed locally, run every `go` command below in Docker, as described in CLAUDE.md under "Building/testing in Docker".

1. **List available updates to direct dependencies**:
   ```bash
   go list -m -u -f '{{if and (not .Main) (not .Indirect) .Update}}{{.Path}} {{.Version}} -> {{.Update.Version}}{{end}}' all 2>/dev/null
   ```
   Don't use `go list -m -u all | grep '\['` for the summary. It lists the whole module graph, mostly build tooling from Tailscale's graph (Kubernetes, AWS SDK, linters) that never compiles into the app.

2. **Check the rest of the stack**: Compare the latest Go release (`curl -s 'https://go.dev/dl/?mode=json'`) with `go` in `go.mod` and `go-version` in `.github/workflows/`. Compare the latest restic release with `RESTIC_VERSION` in `scripts/download-restic.sh`.

3. **Display summary**: Show the user which direct dependencies have updates, and whether Go or restic is behind.

## Update Direct Dependencies

1. **Update Tailscale without `-u`**: Run `go get tailscale.com@latest` on its own. It must not be given `-u`, because that would push its tightly coupled dependencies (gvisor, wireguard-go) past the versions the Tailscale release pins and was tested with.

2. **Update every other direct dependency with `-u`**: The list comes from `go.mod`, so a dependency added later is included automatically:
   ```bash
   go get -u $(go list -m -f '{{if and (not .Main) (not .Indirect)}}{{.Path}}{{end}}' all 2>/dev/null | grep -vx tailscale.com)
   ```
   `-u` also moves their shared indirect dependencies (`golang.org/x/*` and others) to their latest versions.

3. **Tidy the module**: Run `go mod tidy` to clean up the go.mod and go.sum files.

## Verify Updates

1. **Run tests**: Execute `go test ./...` to ensure all tests pass with the updated dependencies.

2. **Run vet**: Execute `go vet ./...` to check for any issues.

3. **Build check**: Optionally run `go build .` to verify the build succeeds.

## Report Results

1. **Show updated packages**: Display which packages were updated and their new versions.

2. **Show test results**: Confirm all tests passed or report any failures.

3. **Remind about GitHub Actions**: Note that GitHub Actions versions should be checked separately via Dependabot PRs or manually in `.github/workflows/`.

## Example Output

```
Checking for dependency updates...

Direct dependencies:
  - tailscale.com v1.92.4 → v1.92.5 (update available)
  - All other direct dependencies are up to date

Updating dependencies...
  go: upgraded tailscale.com v1.92.4 => v1.92.5
  go: upgraded golang.org/x/sys v0.39.0 => v0.40.0
  (plus transitive dependency updates)

Running go mod tidy...
Running tests...
  ok  neubibackup  0.352s
  ok  neubibackup/internal/app  1.184s
  ... (all packages pass)

Running go vet...
  No issues found

Summary:
  - Updated 1 direct dependency
  - Updated 17 indirect dependencies
  - All tests pass
  - No vet issues

Note: GitHub Actions are managed via Dependabot. Check for pending PRs.
```
