`uams-web/patches-pestphp-pest` is a Composer package that carried patches UAMS-Web repositories applied to `pestphp/pest` with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x.

The package carries no patch: its one patch is retired in favor of `pestphp/pest` `v5.4.0`. This wiki holds the record of the patch set, how to check a patch against its upstream release, how the package is versioned, and troubleshooting. The [README](https://github.com/UAMS-Web/patches-pestphp-pest#readme) keeps the overview, how to stop using the package, and what the retired patch did.

## Getting started

- [Stop using this package (README)](https://github.com/UAMS-Web/patches-pestphp-pest#stop-using-this-package): remove it from an application or an add-on.

## Guides

- [Verifying the patch set](Verifying-the-patch-set.md): apply a patch to the upstream release it is written against.

## Troubleshooting

- [Troubleshooting](Troubleshooting.md): one entry per symptom, with its cause and fix.

## Reference

- [Patches](Patches.md): the upstream pin and the retired patch.
- [Versioning](Versioning.md): which change makes a patch, minor or major release.

## Project

- [Project](Project.md): where the package is developed, how a patch is retired, and how to report a problem.
