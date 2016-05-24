Local software to be installed under `C:\opt`
## PATH configuration ##
Add `C:\opt\bin` in front of `PATH`

## Unix-like command line: MSYS2 ##
1. Download the [MSYS2 installer](https://msys2.github.io/)
1. Execute it (double-click → click `Run` → click `Install`)
1. Define the installation folder as `C:\opt\msys64`, press `Continue`
   ![Where to install MSYS2](images/msys2_folder_where_to_install.png)
1. Open an MSYS2 Shell and set your proxy credentials:

	```bash
	$ export http_proxy=http://id:password@pac.eurocontrol.int:9512
	```
	This will be later saved in your configuration paramenters...
1. follow the installation instructions as from point 5 in https://msys2.github.io/ (set again your proxy credentials every time you close the MSYS2 terminal...in fact you should save it in your shell settings...see some relevant wiki entry)
1. Install other essential tools (**NOTE**: `git` is already installed)
    * certificates for git

      ```shell
      $  pacman -S mingw-w64-x86_64-ca-certificates ca-certificates
      ``` 

    * diff utils

      ```shell
      $  pacman -S diffutils
      ``` 

    * other unix utils

      ```shell
      $  pacman -S man-pages-posix
      $  pacman -S ruby
      ``` 

## jq - command line JSON processor ##
1. Download (the 64-bit version of) [jq](http://stedolan.github.io/jq/download/)
1. copy the executable under `C:\opt\bin`

## dot files ##
Describe how to set them up

## R and R Studio ##
Follow the instruction from [Swirl](http://swirlstats.com/students.html).

Install R from installer: it will work even without admin rights.
Please install R Studio from zip file not the installer.

Select `c:\opt` as base installation so that R and R Studio will be in folders like `C:\opt\R\R-3.1.3` and `C:\opt\R\RStudio-0.98.1091`.

## Sublime 3 ##
Download and unzip Sublime 3 portable version from http://www.sublimetext.com/3.

Put it under `c:\opt\Sublime Text 3`

Now install Package Manager

* Copy the code from https://packagecontrol.io/installation
* Paste it in the console
* Add your proxy credentials to `ProxyHandler()`.
  It will be something like
  
  `ProxyHandler({"http":"http://id:password@pac.eurocontrol.int:9512"})`

  Of course use your own `id` and `password` ;-)


## Oracle SQL Developer ##
1. Download [SQL Developer 64bit version / no JRE from Oracle](http://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html) (make sure the version is NO JRE)
1. Unzip it under `C:\opt`, it will create a folder like `sqldeveloper-4.1.0.19.07`
1. Now download and install [Java 8 SDK from Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html).
   You typically need admin rights to install it but that is not really needed for us. You just need to follow the steps below which are based on [this blog entry](http://www.davismol.net/2014/08/31/installing-the-jdk-on-a-windows-machine-without-administrator-privileges/):
   * Download the file but don't execute it. Open it with `7zip` and extract the contents to `C:\opt\jdk`. It might be that the last version of jdk on the link above will not allow you to unzip the file.  Try a previous one. If it doesn't work, try again an older one. 
   * download [this .bat script](media/installjdk.bat) and put it in `C:\Users\yourid`
   * from a MS terminal (start and type 'cmd') goto `C:\Users\yourid` execute the batch file
   * when asked provide the path where the JDK has been extracted, i.e. `C:\opt\jdk`
1. Open a folder to `C:\opt\sqldeveloper-4.1.0.19.07` and open `sqldeveloper`
1. You might be asked to enter the full pathname for the JDK, please enter it.
   (This will be saved in `/c/Users/spi/AppData/Roaming/sqldeveloper/4.1.0/product.conf`, see the `SetJavaHome` line. You can edit it if you made a mistake.)





## Others under evaluation or To Be Described ##
* Python for Data Processing and Scientific Computing, i.e. [Anaconda](https://store.continuum.io/cshop/anaconda/)

## Tips & Tricks ##
* using `git`/`git gui` you have to remember to set `HTTP_PROXY` and `HTTPS_PROXY` to `https://user:password@pac.eurocontrol.int:9512`

  In a `bash` (under `cygwin`) session this can be done *temporarily* as

  ```bash
  $ export HTTP_PROXY=http://user:password@pac.eurocontrol.int:9512
  $ export HTTPS_PROXY=http://user:password@pac.eurocontrol.int:9512
  ```

  A better option is to set it up (and remember to update it everytime you password expires) in your `.bash_profile` (make it read/write only by the owner `chmod go-rw ~/.bash_prolile`). If you want to know more about bash setup, read [this][scratch].


[scratch]: http://www.linuxfromscratch.org/blfs/view/svn/postlfs/profile.html "bash setup"