# Dependabot Gradle Lockfile Bug Reproduction

Minimal reproduction for a Dependabot bug where it fails to update Gradle lockfiles in multi-project builds.

## The Bug

Dependabot's Gradle lockfile support ([dependabot/dependabot-core#12853](https://github.com/dependabot/dependabot-core/pull/12853)) does not work with multi-project builds. When a subproject has its own `gradle.lockfile`, Dependabot updates the version in `libs.versions.toml` but does not regenerate the subproject lockfile, causing the build to fail.

## Expected Behavior

When Dependabot bumps `commons-lang3` in `libs.versions.toml`, it should also update `app/gradle.lockfile`.

## Actual Behavior

Dependabot only updates `libs.versions.toml` and leaves the lockfile unchanged, breaking the build.
