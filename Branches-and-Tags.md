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

### _x.y.z_ branches.
   * When a release is about to be ready, a branch `x.y.z`, where the release will be finalized, is created.
   * When the release has been made, that is, the tag `maxscale-x.y.z` has been created, the branch is retained. However, after the release has been made **only documentation updates may be made in that branch**.
   * When the release is ready, the branch `x.y.z` is merged to `x.y`.

### _x.y_ branches

   * The `x.y` branch contains everything from the latest `x.y.z` branch, that is, everything that was in `maxscale-x.y.z` plus whatever documentation modifications have been made after the release. In practice, whenever the branch `x.y.z` is modified, the branch needs to be merged to the branch `x.y`.
   * If a release `x.y.z+1` needs to be made, a branch _x.y.z+1_ is created from `x.y`.