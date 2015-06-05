For the generation of the PRU web site we need

1. Jekyll, which needs
  1. Ruby
1. Pandoc
1. Git

# Jekyll on Windows
Follow the instructions from [Julian Thilo](http://jekyll-windows.juthilo.com/) for installing

1. install [Ruby](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/) `v2.1.6` (please, put your Ruby in `C:\opt\`) and
1. and the relevant DevKit for Ruby 2.0 64 bits (please, put your Ruby DevKit in `C:\opt\RubyDevKit\`)
1. From a `PowerShell` or `cmd` terminal install `jekyll` and `bundler`:

   ```shell
   ~> gem install jekyll
   ~> gem install bundler
   ```
1. Install [Git for Windows](https://msysgit.github.io/) preferably under `C:\opt`
1. Then [install Jekyll](http://jekyll-windows.juthilo.com/2-jekyll-gem/) and all the gems for our site.
   * First clone the repo (somewhere in your HOME dir)

      ```shell
      ~> cd C:\opt\msys64\home\spi\git
      ~> git clone --recursive https://github.com/euctrl-pru/website.git
      ```

   * then install the required gems
      ```shell
      ~> cd website
      ~> bundler install
      ```

# Pandoc on Windows
Choose the most recent release with a windows installer from the [download page](https://github.com/jgm/pandoc/releases), i.e. `v1.14.0.1` and install it.