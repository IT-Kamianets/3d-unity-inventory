# Breaking changes

What games must change when they move to a new version of this package. Newest first. While the package is
`0.x`, a breaking change is a `minor` bump; list it here in the same pull request.

## 0.3.0

Needs Unity 6000.7 or newer. Upgrade the project first, or stay on the previous tag. No API was removed.

## 0.2.0

- Data from a newer schema than the code reads now leaves the container empty and sets `LoadProblem`, instead of
  loading it. `FromData(null)` returns null. `ToData` writes `schemaVersion`.
- Engine dependencies are declared in `package.json`.

## 0.1.0

First release; nothing to migrate.
