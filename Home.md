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

Last but not least also a custom version of openSUSE's repository can be checked:
```
$ zypper-upgraderepo --check-to 15.0
```
### Override a repo's URL while checking
When an error occurred is possible to test a suggested URL without leaving the console simply overriding the Nth repository with the `--override-url` option and re-run the test again:
```
$ zypper-upgraderepo --check-next --override-url 4,http://domain.org/new-path/15.0/
```

## Backup
Before to make any change to the repository's list a backup of them is highly recommended.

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
Once the repo's check for the next version gives good results it's possible to upgrade the repositories and finally the distro.

### Upgrade to the next version
Upgrade the repositories to the next versions is easy with this command:
```
$ sudo zypper-upgraderepo --upgrade
```
It will replace the old repositories with the new ones all at once instead to change them one by one with the command `zypper mr ...`.

When a bad url is detected you can replace it automatically appending one or more `--override-url` option:
```
$ sudo zypper-upgraderepo --upgrade --override-url 2,http://domain.org/correct/path/15.0/ --override-url 3,http://anotherdomain.org/another-path/15.0
```


