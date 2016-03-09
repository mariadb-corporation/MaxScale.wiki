# Documenting MaxScale

**Summary**
* The official MaxScale documentation resides in the MariaDB [Knowledge Base](https://mariadb.com/kb/en/mariadb-enterprise/mariadb-maxscale/).
* The _Knowledge Base_ content is pulled from the [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) repository.
* During development, the documentation is written and updated in the _Documentation_ directory in the [MaxScale](https://github.com/mariadb-corporation/MaxScale) repository.
* At release time, the _Documentation_ directory in [MaxScale](https://github.com/mariadb-corporation/MaxScale) is pushed using `git subtree` to [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation).
* Between releases, in case there is an urgent need to make a correction to the documentation, [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) is updated directly. Subsequently, the _Documentation_ directory of the _develop_ branch in [MaxScale](https://github.com/mariadb-corporation/MaxScale) is updated using `git subtree pull`.
* Whenever [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) is updated, the _Knowledge Base_ content must be pulled anew.