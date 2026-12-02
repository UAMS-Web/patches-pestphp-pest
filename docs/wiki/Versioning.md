Written against <release>.

How a change to this package is numbered. Consumers require it with a caret constraint (`^1.0`), so a patch or minor release reaches them on their next `composer update` and a major release does not.

| Change | Release |
| --- | --- |
| A patch's content changes, same upstream pin | patch |
| A patch is added or retired, or the pin moves within the upstream major | minor |
| The pin moves to a new upstream major | major |

For example, moving the `<vendor>/<package>` pin from `<x.y.z>` to a later release on the same major line is a minor release, and moving it to the next major is a major one.

Published releases are listed on the [Releases](https://github.com/UAMS-Web/patches-template/releases) page.

## Reference

- [Patches](Patches.md): the current pins and the patch list.
- [Project](Project.md): how a patch is retired.
