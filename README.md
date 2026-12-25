# uams-web/patches-pestphp-pest

Patches that UAMS-Web repositories applied to [`pestphp/pest`](https://github.com/pestphp/pest) with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x.

**This package carries no patch.** Its one patch is retired: `pestphp/pest` `v5.4.0` carries the fix. The package pins `pestphp/pest` to exactly `5.4.0` in its last release line, and nothing new should require it.

The [wiki](https://github.com/UAMS-Web/patches-pestphp-pest/wiki) holds the reference for versioning, verification and troubleshooting.

## Stop using this package

In the consumer's root `composer.json`, remove `uams-web/patches-pestphp-pest` and its `vcs` entry under `repositories`, require `pestphp/pest` `^5.4`, and remove any `patches.json` entry that names a file of this package. Then update the lock and check that `patches.lock.json` no longer names the package.

A project whose `vendor-dir` is not `vendor` also needs the PHPUnit `bootstrap` entry to point at its own Composer autoloader ([`pestphp/pest#2053`](https://github.com/pestphp/pest/pull/2053)).

## Patches

None.

- **Retired: `pestphp-pest-composer-autoload-path.patch`**, which made `bin/pest` load the autoloader Composer's bin proxy names instead of `<project>/vendor/autoload.php`. `pestphp/pest#2053` does this upstream from `v5.4.0`, so nothing was filed there. Added for UAMS-Web/patches-pestphp-pest#2; retired by UAMS-Web/patches-pestphp-pest#7.

## Versioning and verifying

How a change to the package is numbered is on the wiki's Versioning page, and how to apply the set to its upstream release by hand is Verifying the patch set.

## License

MIT, see `LICENSE`. The patches modify `pestphp/pest`, which is licensed MIT.
