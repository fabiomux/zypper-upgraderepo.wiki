# Welcome to the Zypper-Upgraderepo wiki!
Zypper-Upgraderepo checks the current and the next version repositories in the order to provide a smoother upgrade procedure using the `zypper dup` command.

Beside this main function, it also backup the whole list of repositories and upgrade themselves all at once.

## Check repositories
The main utility is the repo's availability check, automatize this operation can save some minute later.

### Check the current repositories
Checking current repositories can be useful also to detect failures during normal updating procedures:
```bash
$ zypper-upgraderepo --check-current
```
A table with three columns will show the _status_, the _reference number_ and the _name_ for each repository and in addition, for problematic repositories, also a _hint_ about suggested changes to make to the _URL_.

The status can be one of these symbols:
- *[V]*: Everything works as expected;
- *[W]*: The URL has been redirected, the printed URL should be replaced with the printed one;
- *[E]*: The URL is invalid, a suggestion will be printed if possible, otherwise is better to find an alternative manually or remove the repository.

### Check next repositories
Before to upgrade the current system we can check the status of the repository's URLs for the next version, which are interpolated simply replacing the current version of openSUSE with the newer.
```bash
$ zypper-upgraderepo --check-next
```
The table's result will have the same columns seen before.

Finally one of the existing available version of openSUSE can be checked:
```
$ zypper-upgraderepo --check-to 15.0
```

## Backup
Before to make any change to the repository's lista a backup of them is highly recommended.

### The single file backup
Zypper itself allows to backup the list of repositories creating a single file:
```
$ zypper lr -e ~/backup.repo
```
And restore the list with:
```
$ zypper ar ~/backup.repo
```

### The multiple file backup
When, for some reason, you want to make a 1:1 backup of all the repositories installed, the switch _--backup_ may help you:
```
$ zypper-upgraderepo --backup ~
```
A _tgz_ file will be placed in the home folder with a squeezed date-time info in the filename.

To restore the list just extract the archive:
```
$ sudo tar -xvf ~/repos-backup...tgz -C /
```

## Upgrade

