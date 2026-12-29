# go-test-summary-example

This repo is a simple demonstration of https://github.com/dmatryx/go-test-summary as a github action.

The repo doesn't do anything special, but it is a simple go app with some tests within.

If the action output here has expired, please review the main action repo for images of the output

Currently the tests are set to include failures to demonstrate the behaviour of the workflows.

## Workflows

* [`push.yaml`](.github/workflows/push.yaml) - everything the action does, as a matrix with one job per path. Each job
  runs `go mod tidy -diff`, `gofmt`, `go vet`, race tests and `govulncheck`, uploads its results as an artifact and adds
  a check run.
* [`push-small.yaml`](.github/workflows/push-small.yaml) - the short form: tests and summary only, with the extra checks
  switched off and untested packages hidden.

The `example` and `second-app` jobs are expected to fail; `untested` should pass.
