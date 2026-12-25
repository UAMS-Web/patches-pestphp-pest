There is nothing to verify: the package carries no patch. If one is added again, apply each patch to a clean clone of the pinned upstream tag with `git apply -p1`, in the order `composer.json` lists them, and check that applying each a second time fails.

## Reference

- [Patches](Patches.md): the upstream pin and the retired patch.
- [A patch fails to apply](Troubleshooting.md#a-patch-fails-to-apply): what a failed patch means.
