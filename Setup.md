Local software to be installed under `C:\opt`
## PATH configuration ##
Add `C:\opt\bin` in front of `PATH`

## Unix-like command line: MSYS ##
1. Download the [MinGW installer](http://sourceforge.net/projects/mingw/files/Installer/)
1. Execute it (double-click → click `Run` → click `Install`)
1. Define the installation folder as `C:\opt\mingw` (eventually creating the missing folders), press `Continue`
1. Select (Mark for Installation) the checkbox `msys-base`
1. Select menu `Installation` → `Apply Changes`
1. Add `C:\opt\mingw\msys\1.0\bin` to your `PATH`

## jq - command line JSON processor ##
1. Download (the 64-bit version of) [jq](http://stedolan.github.io/jq/download/)
1. copy the executable under `C:\opt\bin`

## dot files ##
Describe how to set them up

## R and R Studio ##
Follow the instruction from [Swirl](http://swirlstats.com/students.html).

Install R from installer: it will work even without admin rights.
Please install R Studio from zip file not the installer.

Select `c:\opt` as base installation so that R and R Studio will be in folders like `C:\R\R-3.1.3` and `C:\opt\R\RStudio-0.98.1091`.

## Others under evaluation or To Be Described ##
* git for Windows: https://msysgit.github.io/
* [Oracle Instant Client](http://www.oracle.com/technetwork/database/features/instant-client/index-100365.html)
* [R and R Studio](http://www.rstudio.com/)
* Python for Data Processing and Scientific Computing, i.e. [Anaconda](https://store.continuum.io/cshop/anaconda/)

## Tips & Tricks ##
* using `git`/`git gui` you have to remember to set `HTTP_PROXY` and `HTTPS_PROXY` to `https://user:password@pac.eurocontrol.int:9512`

  In a `bash` (under `cygwin`) session this can be done *temporarily* as

  ```bash
  $ export HTTP_PROXY=https://user:password@pac.eurocontrol.int:9512
  $ export HTTPS_PROXY=https://user:password@pac.eurocontrol.int:9512
  ```

  A better option is to set it up (and remember to update it everytime you password expires) in your `.bash_profile` (make it read/write only by the owner `chmod go-rw ~/.bash_prolile`). If you want to know more about bash setup, read [this][scratch].

A diagram

{{{{{{ blue-modern
  alice->bob: Test
  bob->alice: Test response
}}}}}}

[scratch]: http://www.linuxfromscratch.org/blfs/view/svn/postlfs/profile.html "bash setup"