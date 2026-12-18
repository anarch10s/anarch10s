# pkgwatch: an empty report was not a successful check

This is an engineering note about a bug in pkgwatch, not a bug bounty disclosure.

pkgwatch compares a local Arch PKGBUILD with a release on GitHub or GitLab.
The original checker skipped packages when the upstream request failed. With
`--json`, a failed check and a successful check with no updates could both
return an empty list and exit successfully.

## Verify the fix

The regression test creates two fake package files. The first lookup fails;
the second returns a newer version. It runs without network access:

```sh
go test ./cmd -run TestCheckKeepsResultsWhenOneUpstreamFails -v
```

The test checks both outcomes: the update from the second package is retained,
and the error from the first is returned. The command prints updates to stdout
and sends errors to stderr. Exit status 1 tells scripts the report is incomplete
without throwing away results they can still use.

[Regression test](https://github.com/anarch10s/pkgwatch/blob/main/cmd/check_test.go)
· [Checker](https://github.com/anarch10s/pkgwatch/blob/main/cmd/check.go)
