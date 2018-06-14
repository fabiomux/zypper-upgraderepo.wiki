# Welcome to the Zypper-Upgraderepo wiki!
Zypper-Upgraderepo checks the current and the next version repositories in the order to provide a smoother upgrade procedure using the `zypper dup` command.

Beside this main function, it also backup the whole list of repositories and upgrade themselves all at once.

## Check repositories
The main purpose is to check the availability of the current repositories, this function can be useful also to detect failures during normal updating procedures:
```bash
$ zypper-upgraderepo --check-current
```
A table with three columns will show the _status_, the _reference number_ and the _name_ for each repository and in addition, for problematic repositories, also a _hint_ about suggested changes to make to the _URL_.

The status can be one of these symbols:
- *[V]*: Everything works as expected;
- *[W]*: The URL has been redirected
- *[E]*: The URL is invalid, a suggestion will be printed if possible, otherwise is better to find an alternative manually or remove the repository

Before to upgrade the current system we can check the status of the repository's URLs for the next version, which are interpolated simply replacing the current version of openSUSE with the newer.
```bash
$ zypper-upgraderepo --check-next
```
The table's result will have the same columns seen before.


