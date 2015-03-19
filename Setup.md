Local software to be installed under `C:\opt`

## Unix-like command line: MSYS ##
1. Download the [MinGW installer](http://sourceforge.net/projects/mingw/files/Installer/)
1. Execute it (double-click → click `Run` → click `Install`)
1. Define the installation folder as `C:\opt\mingw` (eventually creating the missing folders), press `Continue`
1. Select (Mark for Installation) the checkbox `msys-base`
1. Select menu `Installation` → `Apply Changes`

## git ##
 GIT: git and bash
  https://msysgit.github.io/


## Others under evaluation ##
* [Oracle Instant Client](http://www.oracle.com/technetwork/database/features/instant-client/index-100365.html)
* [R and R Studio](http://www.rstudio.com/)
* Python for Data Processing and Scientific Computing, i.e. [Anaconda](https://store.continuum.io/cshop/anaconda/)

## Setup ##
* [ ] Prepare a (versioned?) zip with all that is needed for easy installation.
* [ ] Environment variables, `PATH`, ...
* [ ] dot files, see relevant repo

## Tips & Tricks ##
* using `git`/`git gui` you have to remember to set `HTTP_PROXY` and `HTTPS_PROXY` to `https://user:password@pac.eurocontrol.int:9512`

  In a `bash` (under `cygwin`) session this can be done *temporarily* as

  ```bash
  $ export HTTP_PROXY=https://user:password@pac.eurocontrol.int:9512
  $ export HTTPS_PROXY=https://user:password@pac.eurocontrol.int:9512
  ```

  A better option is to set it up (and remember to update it everytime you password expires) in your `.bash_profile` (make it read/write only by the owner `chmod go-rw ~/.bash_prolile`). If you want to know more about bash setup, read [this][scratch].



[scratch]: http://www.linuxfromscratch.org/blfs/view/svn/postlfs/profile.html "bash setup"