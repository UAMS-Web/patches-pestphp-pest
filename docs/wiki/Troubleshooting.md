- [Pest stops with a missing Symfony class in a project with its own vendor directory](#pest-stops-with-a-missing-symfony-class-in-a-project-with-its-own-vendor-directory)
- [A patch fails to apply](#a-patch-fails-to-apply)

## Pest stops with a missing Symfony class in a project with its own vendor directory

`vendor-dev/bin/pest` (or the project's own `vendor-dir`) stops with `Class "Symfony\Component\Console\Input\ArgvInput" not found` before any test runs.

**Cause:** before `v5.4.0`, `bin/pest` includes `<project>/vendor/autoload.php` whenever that file exists, so a project that keeps a different autoloader in `vendor/` loads the wrong one.

**Fix:** require `pestphp/pest` `^5.4` and remove this package, as the [README](https://github.com/UAMS-Web/patches-pestphp-pest#stop-using-this-package) shows.

## A patch fails to apply

`composer install` or `composer update` stops with an error that a patch of this package could not be applied to `pestphp/pest`.

**Cause:** the consumer still lists the retired patch, in its own `patches.json` or from a `1.0` release of this package, while a release that no longer needs it is installed.

**Fix:** remove the package and its patch entries, as the [README](https://github.com/UAMS-Web/patches-pestphp-pest#stop-using-this-package) shows.
