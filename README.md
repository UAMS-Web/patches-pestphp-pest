# uams-web/patches-pestphp-pest

Patches that UAMS-Web repositories apply to [`pestphp/pest`](https://github.com/pestphp/pest) with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x. One package replaces the copies each repository carried, so a patch is changed once and retires everywhere in one release.

This package pins `pestphp/pest` to exactly `5.3.7`. Every patch is written against that release.

The [wiki](https://github.com/UAMS-Web/patches-pestphp-pest/wiki) holds the reference for the patch set, versioning, verification and troubleshooting.

## Install

This package is read from GitHub with a `vcs` repository, not from Packagist. The consumer's root `composer.json` lists it (Composer reads `repositories` only from the root project):

```json
"repositories": [
  { "type": "vcs", "url": "https://github.com/UAMS-Web/patches-pestphp-pest.git" }
]
```

An application requires it in `require` (the plugin applies a dependency's patches only from `packages` in `composer.lock`):

```bash
composer require --no-plugins uams-web/patches-pestphp-pest:^1.0
```

A package that another repository installs (an add-on) requires it with `--dev` and lists the patch files in its own root `patches.json`. The full procedure is the `upstream-patch-lifecycle` skill's *Moving a consumer to the package*.

Patch paths are relative to the consumer's root and start `vendor/uams-web/patches-pestphp-pest/patches/`, so a consumer with a non-default `vendor-dir` is not covered.

## Patches

Applied in the order of `composer.json`. A later patch is cut against the output of the earlier ones, so none is reordered without re-cutting those after it.

No patch is carried yet. The first is added for UAMS-Web/uamswp-seopress#48, and each entry will say what the patch changes, the failure it removes, and when it retires.

## Versioning and verifying

How a change to the package is numbered is on the wiki's Versioning page, and how to apply the set to its upstream release by hand is Verifying the patch set.

## License

MIT, see `LICENSE`. The patches modify `pestphp/pest`, which is licensed MIT.
