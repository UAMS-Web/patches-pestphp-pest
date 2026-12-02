`uams-web/<repository>` is a Composer package of patches that UAMS-Web repositories apply to `<vendor>/<package>` with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x. State in one sentence what the patches fix.

This wiki holds the reference for the patch set, how to check it against its upstream release, how the package is versioned, and troubleshooting. The [README](https://github.com/UAMS-Web/patches-template#readme) keeps the overview, installation, and what each patch fixes and why.

## Getting started

- [Installation (README)](https://github.com/UAMS-Web/patches-template#install): add the package to an application or an add-on.

## Guides

- [Verifying the patch set](Verifying-the-patch-set.md): apply each patch to the upstream release it is written against.

## Troubleshooting

- [Troubleshooting](Troubleshooting.md): one entry per symptom, with its cause and fix.

## Reference

- [Patches](Patches.md): the release each patch targets, the order they apply in, and the changes and tickets behind them.
- [Versioning](Versioning.md): which change makes a patch, minor or major release.

## Project

- [Project](Project.md): where the package is developed, how a patch is retired, and how to report a problem.
