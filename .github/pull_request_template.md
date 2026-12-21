## What this changes

<!-- What does this pull request do, and why? Link the issue or ticket. -->

## Production readiness

<!-- Tick what you have checked. Delete the lines that don't apply to this change. -->

**Access and data**

- [ ] New pages and endpoints check authentication and authorization on the server.
- [ ] No secrets, keys or credentials in code, config, logs or screenshots.
- [ ] New environment variables are documented and set in every environment.
- [ ] Schema changes are in a migration that works with the previous release and has been tested.

**Safety**

- [ ] User input is validated on the server, and output is encoded.
- [ ] New public or paid-per-call endpoints have rate limits or quotas.
- [ ] Errors are caught, reported to monitoring, and shown to users without internal details.

**Delivery**

- [ ] CI is green: build, type checks, lint, tests and secret scan.
- [ ] Tested in a preview or staging environment.
- [ ] Rollback plan: <!-- revert this PR / switch off flag X / run the down migration -->
- [ ] Docs, runbook or changelog updated if behaviour changed.

## How to verify

<!-- Steps a reviewer can follow, or screenshots for UI changes. -->
