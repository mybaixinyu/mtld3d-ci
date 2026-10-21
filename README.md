# mtld3d-ci

A GitHub Actions workflow that builds a production-profile bundle of
[athei/mtld3d](https://github.com/athei/mtld3d) from any commit, so a merged but
unreleased version can be tried before upstream cuts the release. It runs the
same `make bundle` as upstream's `release` job. Nothing here is a fork and no
upstream code is copied.

Run it from the Actions tab (workflow `bundle`), or:

    gh workflow run bundle.yml -f ref=<commit-or-branch>

With `-f patches=<dir>`, the patches in `patches/<dir>` are committed on top
of the ref first, so the binaries are stamped `<ref>-N-gSHA` and never pass
for the ref itself. The pins in the workflow are the ones athei/mtld3d's
`ci.yml` has at v0.14.1; a ref that pins others needs them copied in.

- `patches/vs-safe-math`: vertex shaders compiled with `MTLMathMode::Safe`
  again, as before athei/mtld3d#1158, pixel shaders still Fast. A diagnostic
  build, to tell whether #1158 is what turned corpse bones in WoW 3.3.5a
  black, grey or invisible depending on the camera.

The result is the `mtld3d-bundle` artifact. The binaries are stamped with
`git describe`, so an untagged commit shows up as `vX.Y.Z-N-gSHA`, not as a
release.
