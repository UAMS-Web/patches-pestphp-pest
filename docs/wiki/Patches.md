Written against <release>.

The patch set at a glance: the upstream release each patch is written against, the order they apply in, the file each one changes, and the changes and tickets behind them. What each patch fixes and how is in the [README's Patches section](https://github.com/UAMS-Web/patches-template#patches), which is kept beside the patch files so the two change together.

## Upstream pins

| Upstream package | Constraint in `composer.json` | Patches written against |
| --- | --- | --- |
| `<vendor>/<package>` | exactly `<version>` | `<tag>` |

## The patches, in order

The patches apply in the order `composer.json` lists them. A later patch is cut against the output of the earlier ones, so none is reordered without re-cutting those after it.

| Order | File | Upstream package | File it changes | Added by | Retirement ticket |
| --- | --- | --- | --- | --- | --- |
| 1 | `<patch-file>.patch` | `<vendor>/<package>` | `<path in the upstream package>` | pull request and ticket | retirement ticket, or none open |

## Reference

- [Verifying the patch set](Verifying-the-patch-set.md): apply each patch to its upstream release.
- [Versioning](Versioning.md): which release a change to this list makes.
