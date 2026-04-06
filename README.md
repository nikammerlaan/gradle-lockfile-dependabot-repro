# Dependabot Gradle Lockfile Bug Reproduction

Minimal reproduction for a Dependabot bug where it fails to update Gradle lockfiles in multi-project builds.

## The Bug

Dependabot claims to support updating Gradle lockfiles when bumping versions in a Gradle version catalog (`gradle/libs.versions.toml`). A fix for this was merged in [dependabot/dependabot-core#12853](https://github.com/dependabot/dependabot-core/pull/12853). However, the fix only works for single-project builds.

In multi-project builds where each subproject has its own `gradle.lockfile`, Dependabot updates the version in `libs.versions.toml` but does **not** regenerate the subproject lockfiles, causing builds to fail.

## Structure

- `app/` and `lib/` — two subprojects, each depending on `commons-lang3` via the version catalog
- `gradle/libs.versions.toml` — version catalog pinning `commons-lang3` to an older version
- `app/gradle.lockfile` and `lib/gradle.lockfile` — dependency lockfiles for each subproject

## Expected Behavior

When Dependabot bumps `commons-lang3` in `libs.versions.toml`, it should also update both `app/gradle.lockfile` and `lib/gradle.lockfile`.

## Actual Behavior

Dependabot only updates `libs.versions.toml` and leaves the lockfiles unchanged, breaking the build.
