This is a fork that adds Italian localization to the upstream app.

This is the new GrapheneOS Camera app based on Android's modern CameraX
library. It replaces AOSP Camera for GrapheneOS.

## Branches and releases

- `main` mirrors upstream GrapheneOS Camera `main`; it is not the build branch.
- `ita-loc` contains the Italian localization and fork build configuration.
  Weblate translation updates should target this branch.
- Release APKs are built from `ita-loc` at the exact commit of an upstream
  release tag.
- Increasing `modVersion` in `app/build.gradle.kts` on `ita-loc` builds and
  publishes a release and creates the corresponding `v<upstream>-it.<mod>`
  tag. Translation updates do not publish automatically.
- The scheduled `Sync upstream and release` workflow merges a new upstream
  release tag into `ita-loc` and publishes the modded release.
- The repository default branch must be `ita-loc` for the scheduled workflow
  to run; `main` remains the upstream mirror.
