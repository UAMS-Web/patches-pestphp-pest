# uams-web/patches-template

Template for a `uams-web/patches-*` repository: a Composer package of patches that UAMS-Web repositories apply to one upstream package with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x. One package replaces the copies each repository carried, so a patch is changed once and retires everywhere in one release.

Use this repository with **Use this template** on GitHub, then follow [Setting up a new patches repository](#setting-up-a-new-patches-repository). Everything below the setup section is the README a new repository keeps, with the placeholders replaced.

## Setting up a new patches repository

1. Create `UAMS-Web/patches-<package>` from this template (public, `main` as the default branch) and set its description to `Patches UAMS-Web repositories apply to <vendor>/<package>`.
2. In `composer.json`, replace `vendor/package` with the upstream package, set `require` to the exact upstream version every patch is written against, and set `name`, `description` and `support` to the new repository.
3. Replace this README with the one under [Template README](#template-readme), and fill in `docs/wiki/` (every page carries a `Written against` line; set it to the release before each tag).
4. Replace the "About this repository" section of `AGENTS.md`.
5. Add the repository to the sync in `UAMS-Web/uams-claude-skills` (profiles `core` and `patches`) so the shared rules, skills and templates stay current. The files under `.claude/`, `.agents/` and `.cursor/` are copies written by that sync and are not edited here.
6. Apply the repository settings baseline with the `repository-settings` skill, and open the filing chain for each patch with the `patch-package` skill.
7. Add one row file per upstream signal to `.github/upstream-watches/` when a patch reaches its upstream report or pull request.

Not set by this template: a Packagist entry, a tag, or a release. The first release is cut after the first patch merges.

## Template README

Everything from here down is the README of a new repository, with `<vendor>/<package>`, `<repository>` and the version placeholders replaced.

```markdown
# uams-web/<repository>

Patches that UAMS-Web repositories apply to [`<vendor>/<package>`](https://github.com/<vendor>/<package>) with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x. One package replaces the copies each repository carried, so a patch is changed once and retires everywhere in one release.

This package pins `<vendor>/<package>` to exactly `<version>`. Every patch is written against that release.

The [wiki](https://github.com/UAMS-Web/<repository>/wiki) holds the reference for the patch set, versioning, verification and troubleshooting.

## Install

This package is read from GitHub with a `vcs` repository, not from Packagist. The consumer's root `composer.json` lists it (Composer reads `repositories` only from the root project):

    "repositories": [
      { "type": "vcs", "url": "https://github.com/UAMS-Web/<repository>.git" }
    ]

An application requires it in `require` (the plugin applies a dependency's patches only from `packages` in `composer.lock`):

    composer require --no-plugins uams-web/<repository>:^1.0

A package that another repository installs (an add-on) requires it with `--dev` and lists the patch files in its own root `patches.json`. The full procedure is the `upstream-patch-lifecycle` skill's *Moving a consumer to the package*.

Patch paths are relative to the consumer's root and start `vendor/uams-web/<repository>/patches/`, so a consumer with a non-default `vendor-dir` is not covered.

## Patches

Applied in the order of `composer.json`. A later patch is cut against the output of the earlier ones, so none is reordered without re-cutting those after it.

- **`<patch-file>.patch`**: what it changes and the failure it removes, in two or three sentences.

  When this patch retires: the condition that makes it unnecessary, named the way the repository's tracking ticket states it, and what has not been measured.

Each description names the ticket that tracks its retirement, where there is one.

## Versioning and verifying

How a change to the package is numbered is on the wiki's Versioning page, and how to apply the set to its upstream release by hand is Verifying the patch set.

## License

MIT, see `LICENSE`. The patches modify `<vendor>/<package>`, which is licensed <license>.
```
