* Each release is tagged with a tag like _X.Y.Z_.
* The branch `master` points to the latest release. **No** development takes place in that branch.
* All new development takes place in the branch `develop`.

**THE FOLLOWING IS WIP**

# Branches and Tags

## Tags

Each release _x.y.z_ is tagged with the tag `maxscale-x.y.z`.

For instance:
   * `maxscale-1.4.3`
   * `maxscale-2.0.0`
   * `maxscale-2.0.1`

## Branches

### `x.y.z` branches.
   * When a release is about to be ready, a branch `x.y.z`, where the release will be finalized, is created.
   * When the release has been made, that is, the tag `maxscale-x.y.z` has been created, the branch is retained. However, after the release has been made **only documentation updates may be made in that branch**.
   * When the release is ready and when any documentation modifications are made to it, the branch `x.y.z` is merged to `x.y` (or `x.y` is created from it).

### `x.y` branches

   * The `x.y` branch contains everything from the latest `x.y.z` branch, that is, everything that was in `maxscale-x.y.z` plus whatever documentation modifications have been made after the release. In practice, whenever the branch `x.y.z` is modified, the branch needs to be merged to the branch `x.y`.
   * If a release `x.y.z+1` needs to be made, the initial development is made in `x.y` and when the release is about to be ready, the branch `x.y.z+1` is created from it.

### The `develop` branch

   * The `develop` branch is where the next `x.y+1.0` release is being developed.
   * When the release is about to become ready, the branch `x.y+1.0` is created and the finishing steps are made there.
   * Following the steps of `x.y.z` branches above, eventually the branch `x.y+1` will be created from `x.y+1.z`.

### Example

When MariaDB MaxScale 2.0.0 Beta had been released there were the following:
   * Branches `2.0.0`, `2.0` and `develop`.
   * Tag `maxscale-2.0.0`.

Initially, branches `2.0.0`, `2.0` and tag `maxscale-2.0.0` referred to the very same commit. `develop` contains everything in `2.0.0` and, in addition, features developed or being developed for `2.1.0`.

The development for `2.0.1` is made in the branch `2.0` from which `2.0.1` is created when the development is about to be finished. The `2.1` development continues in `develop`.

When MariaDB MaxScale 2.0.1 GA have been released there will be the following:
   * Branches `2.0.0`, `2.0.1`, `2.0` and `develop`.
   * Tags `maxscale-2.0.0` and `maxscale-2.0.1`.

Branch `2.0.0` and tag `maxscale-2.0.0` will still refer to the same commit (provided no pure documentation updates have been made to the branch `2.0.0`), and branches `2.0.1` and `2.0` and tag `maxscale-2.0.1` will refer to the same commit. `develop` will contain everything in `2.0.1`and in, addition, features developed or being developed for `2.1.0`.