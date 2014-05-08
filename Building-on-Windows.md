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

## Visual Studio Express 2012
Step 7 (running `vcbuild.bat`) also generates the Snow Crash MSVS solution file - `snowcrash.sln`. You can find it inside the `snowcrash/build` directory and open it with your Visual Studio.

## Execute Cucumber Tests
In order to use cucumber test you need to follow these steps, note that cucumber has been set to use release executable of SnowCrash.

1. [Install Ruby 1.9.3-p545](http://rubyinstaller.org/downloads/)

2. [Installing RubyGems](https://rubygems.org/pages/download)

3. Use the command-line to install bundle 

        > gem install bundle

4. Run `vcbuild.bat` using following option 

        > vbuild.bat test inttest

note that it is also recommended for better readability to use [ansicon](https://github.com/adoxa/ansicon/downloads)

Also in case of running cucumber test by `__bundle exec cucumber__`, the file [env.rb](https://github.com/apiaryio/snowcrash/blob/1f727bbe22aa7e14b8c5dbbfcac2ba12b54e01c5/features/support/env.rb#L9) have to be modified in order to use the desired executable(Debug or Release).