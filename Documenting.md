# Documenting MaxScale

**Summary**
* The _official_ MaxScale documentation resides in the [MariaDB Knowledge Base](https://mariadb.com/kb/en/mariadb-enterprise/mariadb-maxscale/).
* The _Knowledge Base_ content is pulled from the [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) repository.
* During development, the documentation is written and updated in the `Documentation` directory in the [MaxScale](https://github.com/mariadb-corporation/MaxScale) repository.
* At release time, the `Documentation` directory in [MaxScale](https://github.com/mariadb-corporation/MaxScale) is pushed using `git subtree` to [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation).
* Between releases, in case there is an urgent need to make a correction to the documentation, [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) is updated directly. Subsequently, the 'Documentation' directory in [MaxScale](https://github.com/mariadb-corporation/MaxScale) is updated using `git subtree pull`.
* Whenever [MaxScale-Documentation](https://github.com/mariadb-corporation/MaxScale-Documentation) is updated, the _Knowledge Base_ content must be pulled anew.