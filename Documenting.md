## Documenting MaxScale

**Summary**
* The official MaxScale documentation resides in the MariaDB [Knowledge Base](https://mariadb.com/kb/en/mariadb-enterprise/mariadb-maxscale/).
* The _Knowledge Base_ content is pulled from the [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) repository.
* During development, the documentation is written and updated in the _Documentation_ directory in the [MaxScale](https://github.com/mariadb-corporation/MaxScale) repository.
* At release time, the _Documentation_ directory in [MaxScale](https://github.com/mariadb-corporation/MaxScale) is pushed using `git subtree` to [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation).
* Between releases, in case there is an urgent need to make a correction to the documentation, [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) is updated directly. Subsequently, the _Documentation_ directory of the _develop_ branch in [MaxScale](https://github.com/mariadb-corporation/MaxScale) is updated using `git subtree pull`.
* Whenever [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) is updated, the _Knowledge Base_ content must be pulled anew.

### During Development

The documentation in the _Documentation_ directory is updated just as if it would be a a regular directory in the repository (which it indeed actually is).

Typically the documentation modifications are done in the same commit where the corresponding source code modifications are made.

### At Release Time

When a release has been frozen and the the tag has been created in the _MaxScale_ repository, the _Documentation_ subtree should be pushed to the _MaxScale-Documentation_ repository, to a branch whose name corresponds to the tag.

For instance, suppose release 1.4.0 is being released. In the _MaxScale_ repository, the final adjustments have taken place in the _release-1.4.0_ branch. When all is finalized, the tag _1.4.0_ is created. At that point, the _Documentation_ directory is pushed as follows:

    $ cd MaxScale
    $ git checkout 1.4.0
    $ git subtree push -P Documentation\
    git@github.com:mariadb-corporation/MaxScale-Documentation.git release-1.4.0

At this point, the maintainer of the MariaDB _Knowledge Base_ should be asked to update the _Knowledge Base_ MaxScale documentation from `git@github.com:mariadb-corporation/MaxScale-Documentation.git` using the branch _release-1.4.0_.

**NOTE**: No tag is created in the _MaxScale-Documentation_ repository.

### Between Releases

If a mistake that needs to be corrected is noticed in the documentation, that correction is now done directly in the _MaxScale-Documentation_ repository.

    $ git clone git@github.com:mariadb-corporation/MaxScale-Documentation.git
    $ cd MaxScale-Documentation
    $ git checkout release-1.4.0
    $ # Edit and fix the mistake.
    $ git push origin release-1.4.0

At this point, the maintainer of the MariaDB _Knowledge Base_ should be asked to update the _Knowledge Base_ MaxScale documentation from the same branch he used when the documentation was updated in conjunction with the previous release.

The changes made in _MaxScale-Documentation_ should now be pulled to the development branch in the _MaxScale_ repository. That ensures that the corrections are included in the documentation of the next release of MaxScale.

    $ cd MaxScale
    $ git checkout develop
    $ git subtree pull -P Documentation \
    git@github.com:mariadb-corporation/MaxScale-Documentation.git release-1.4.0

### Why a Tag in _MaxScale_ and a Branch in _MaxScale-Documentation_

When a release has been made, the source is frozen and can no longer be changed (without another release). Consequently, the source of a release in the _MaxScale_ repository is marked with a tag (which can be moved, but we do **not** do that).

However, the documentation of a release can change after it has been released - explanations can be clarified and mistakes be corrected - and consequently the documentation of a release is identified with a branch; the tip of the release specific branch identifies the most up to date documentation.

If a tag were used, it would either have to be moved after each correction or then a new tag would have to be created for each correction, which would increase the maintenance burden (also at the _Knowledge Base_ side), for no good reason.