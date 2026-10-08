# mtld3d-ci

A GitHub Actions workflow that builds a production-profile bundle of
[athei/mtld3d](https://github.com/athei/mtld3d) from any commit, so a merged but
unreleased version can be tried before upstream cuts the release. It runs the
same `make bundle` as upstream's `release` job. Nothing here is a fork and no
upstream code is copied.

Run it from the Actions tab (workflow `bundle`), or:

    gh workflow run bundle.yml -f ref=<commit-or-branch>

The result is the `mtld3d-bundle` artifact. The binaries are stamped with
`git describe`, so an untagged commit shows up as `vX.Y.Z-N-gSHA`, not as a
release.
