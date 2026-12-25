The package carries no patch. Its upstream pin, and the patch it used to carry:

## Upstream pins

| Upstream package | Constraint in `composer.json` | Patches written against |
| --- | --- | --- |
| `pestphp/pest` | exactly `5.4.0` | none |

## Retired patches

| File | File it changed | Added by | Retired by | Why |
| --- | --- | --- | --- | --- |
| `pestphp-pest-composer-autoload-path.patch` | `bin/pest` | UAMS-Web/patches-pestphp-pest#2, for UAMS-Web/uamswp-seopress#48 | UAMS-Web/patches-pestphp-pest#7 | `pestphp/pest#2053`, in `v5.4.0` |

## Reference

- [Verifying the patch set](Verifying-the-patch-set.md): apply a patch to its upstream release.
- [Versioning](Versioning.md): which release a change to this list makes.
