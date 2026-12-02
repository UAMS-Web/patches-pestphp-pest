Written against v1.0.0.

The patch set at a glance: the upstream release each patch is written against, the order they apply in, the file each one changes, and the changes and tickets behind them. What each patch fixes and how is in the [README's Patches section](https://github.com/UAMS-Web/patches-pestphp-pest#patches), which is kept beside the patch files so the two change together.

## Upstream pins

| Upstream package | Constraint in `composer.json` | Patches written against |
| --- | --- | --- |
| `pestphp/pest` | exactly `5.3.7` | `v5.3.7` |

## The patches, in order

The patches apply in the order `composer.json` lists them. A later patch is cut against the output of the earlier ones, so none is reordered without re-cutting those after it.

| Order | File | Upstream package | File it changes | Added by | Retirement ticket |
| --- | --- | --- | --- | --- | --- |
| 1 | `pestphp-pest-composer-autoload-path.patch` | `pestphp/pest` | `bin/pest` | UAMS-Web/patches-pestphp-pest#2, for UAMS-Web/uamswp-seopress#48 | UAMS-Web/patches-pestphp-pest#2 |

## Reference

- [Verifying the patch set](Verifying-the-patch-set.md): apply each patch to its upstream release.
- [Versioning](Versioning.md): which release a change to this list makes.
