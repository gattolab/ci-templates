# Shared application CI

`app-ci.yml` is a reusable GitHub Actions workflow. Each application repository
calls it with its GitOps application name and provides the GitOps repository and
an access token secret (`GITOPS_PAT`) that can push to the GitOps repository.
The caller must contain a `Dockerfile` and a
`scripts/smoke-test.sh IMAGE` command.

The workflow tests pull requests. On `main`, it publishes and tests a GHCR image,
then uses the provided token in a separate job to update that application's
development overlay in the GitOps repository. See the parent demo README for
setup, repository permissions, and security considerations.
