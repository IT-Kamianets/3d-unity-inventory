# Changelog

## 0.2.0

- Data from a newer schema leaves the container empty (`LoadProblem` says why); `FromData(null)` gives null; `ToData` writes `schemaVersion`.
- Engine dependencies are declared in `package.json`, so a registry resolves the whole tree.

## 0.1.0

- `ItemContainer`: slots, stack limits, add, remove, transfer, change event, portable data.
