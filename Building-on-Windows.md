1. [Install Visual Studio Express 2012 for Windows Desktop](http://www.microsoft.com/visualstudio/eng/downloads#d-express-windows-desktop)
2. [Install Python 2.7](http://www.anthonydebarros.com/2011/10/15/setting-up-python-in-windows-7/)
3. [Install Git](http://windows.github.com)
4. Clone `apiaryio/snowcrash` using GitHub client or `git` in Git Shell
5. Update the submodules using `git submodule update --init`
6. Open `Command Prompt` and change directory (`cd`) to Snow Crash e.g.:

        > z:
        > cd Apiary\snowcrash

7. Run `vcbuild.bat`:

        > vcbuild.bat

8. Run Snow Crash tests:

        > vbuild.bat test

## Visual Studio Express 2013
Step 7 (running `vcbuild.bat`) also generates the Snow Crash MSVS solution file - `snowcrash.sln`. You can find it inside the `snowcrash/build` directory and open it with your Visual Studio.

### Using Older Version of Visual Studio
`vcbuild.bat` can also generate solution for MSVC 2008 and newer versions, which changes in [Configure File](https://github.com/apiaryio/snowcrash/blob/master/configure#L193) have to be done accordingly. note that in order to compile the code you have to already installed [Visual C++ 2008 Feature Pack Release](http://www.microsoft.com/en-us/download/details.aspx?id=6922).

## Execute Cucumber Tests
In order to use cucumber test you need to follow these steps, note that cucumber has been set to use release executable of SnowCrash.

1. [Install Ruby 1.9.3-p545](http://rubyinstaller.org/downloads/) (check `Add Ruby executable to your PATH` on the installation)

2. [Installing RubyGems](https://rubygems.org/pages/download)

3. Use the command-line to install bundle 

        > gem install bundle

4. Run `vcbuild.bat` using following option 

        > vbuild.bat inttest

note that it is also recommended for better readability to use [ansicon](https://github.com/adoxa/ansicon/downloads)

Also in case of running cucumber test by `bundle exec cucumber`, the auto generated file `env-win.rb` located in `.\features\support` line no.7 have to be modified in order to use the desired executable(`Debug` or `Release`).