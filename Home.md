# MaxScale Wiki

Welcome to the MaxScale wiki! This wiki contains useful information mostly meant for people who are interested in building MaxScale from source code.

## Building MaxScale from Source Code
For information on how MaxScale works, how to set it up and how to manage it, please take a look at the [official documentation](https://github.com/mariadb-corporation/MaxScale/blob/master/Documentation/Documentation-Contents.md). For those of you interested in building MaxScale from source code, you should first take a look at the [Building MaxScale from Source Code](https://github.com/mariadb-corporation/MaxScale/blob/master/Documentation/Getting-Started/Building-MaxScale-from-Source-Code.md) document.

## Branches
The `master` branch always points to the last stable release of MaxScale. Only things that are updated in it between releases is the documentation. Active development is done on the `develop` branch. If you're looking to build MaxScale for use, you should use the `master` branch. If you plan to develop MaxScale, you should use the `develop` branch.

## Pull Requests
If you find something that can be improved upon, you can do a pull request from your own MaxScale fork to the MaxScale repository. Before doing a pull request, make sure the change has not already been done on the `develop` branch. This is why pull requests are only accepted on the `develop` branch since that's where the active development is done.