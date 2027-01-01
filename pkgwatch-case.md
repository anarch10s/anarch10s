# When an empty update report hides a failed lookup

An upstream timeout used to produce the same JSON and exit status as a clean check. A scheduled job could miss a failed lookup for days.

Reproduce the partial failure in [pkgwatch](https://github.com/anarch10s/pkgwatch) with:

```sh
go test ./cmd -run TestCheckKeepsResultsWhenOneUpstreamFails -v
```

The [test](https://github.com/anarch10s/pkgwatch/blob/main/cmd/check_test.go) uses two synthetic packages. The first lookup fails. The second returns an update. The [checker](https://github.com/anarch10s/pkgwatch/blob/main/cmd/check.go) keeps the update on stdout, writes the error to stderr and exits 1. Check the exit status before accepting an empty report.
