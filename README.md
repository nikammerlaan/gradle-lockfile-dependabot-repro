# Dependabot Gradle Lockfile Bug Reproduction

Minimal reproduction for a Dependabot bug where it fails to update Gradle lockfiles in multi-project builds.

## The Bug

Dependabot claims to support updating Gradle lockfiles when bumping versions in a Gradle version catalog (`gradle/libs.versions.toml`). A fix for this was merged in [dependabot/dependabot-core#12853](https://github.com/dependabot/dependabot-core/pull/12853). However, the fix only works when the lockfile is at the project root.

In multi-project builds where subprojects have their own `gradle.lockfile`, Dependabot updates the version in `libs.versions.toml` but does **not** regenerate the subproject lockfile, causing the build to fail.

## Root Cause

In [`lockfile_updater.rb`](https://github.com/dependabot/dependabot-core/blob/main/gradle/lib/dependabot/gradle/file_updater/lockfile_updater.rb), lockfile discovery filters by `file.directory == build_file.directory`. When the build file is `gradle/libs.versions.toml`, this only matches lockfiles in the `gradle/` directory — subproject lockfiles like `app/gradle.lockfile` are never found, so the updater returns early without regenerating them.

## Structure

- `app/` — a subproject depending on `commons-lang3` via the version catalog
- `gradle/libs.versions.toml` — version catalog pinning `commons-lang3` to an older version
- `app/gradle.lockfile` — dependency lockfile for the subproject

## Expected Behavior

When Dependabot bumps `commons-lang3` in `libs.versions.toml`, it should also update `app/gradle.lockfile`.

## Actual Behavior

Dependabot only updates `libs.versions.toml` and leaves the lockfile unchanged, breaking the build.
