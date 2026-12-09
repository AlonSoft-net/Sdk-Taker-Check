# SDK taker check

A stand-in project for [Dev Workflows](https://github.com/AlonSoft-net/Dev-Workflows)' SDK taker. It pins an older
patch of the .NET SDK on `dev`, so the taker's run takes the newest patch of that feature band through
`integration/sdk-<version>`, and lands it on `dev` once the full workflow passes there.

- `full.yml` is the full workflow: on a push to `integration/**`, its job `Gate` installs exactly the pinned SDK, and
  checks that `dotnet --version` is the pin.
- `release.yml` names `full.yml` in its release check, as the taker reads it.
- The repository holds Dev Workflows' rulesets, with the taker's App as a bypass actor on the pull-request ruleset.
