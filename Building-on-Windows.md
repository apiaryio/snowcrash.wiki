## Build Snow Crash

1. [Install Visual Studio Express for Windows Desktop](http://www.microsoft.com/visualstudio/eng/downloads#d-express-windows-desktop)
2. [Install Python 2.7](http://www.anthonydebarros.com/2011/10/15/setting-up-python-in-windows-7/)
3. [Install Git](http://windows.github.com)
4. Clone `apiaryio/snowcrash` recursively using GitHub client or `git clone --recursive` in the Git Shell
5. Open `Command Prompt` and change directory (`cd`) to Snow Crash e.g.:

        > z:
        > cd Apiary\snowcrash

6. Run `vcbuild.bat`:

        > vcbuild.bat

7. Run Snow Crash tests:

        > vbuild.bat test

8. Run Snow Crash integration tests (optional)

        > vbuild.bat inttest

## Visual Studio Solution File
Running `vcbuild.bat` (step 6) also generates the Snow Crash MSVS solution file - `snowcrash.sln`. You can find it inside the `snowcrash/build` directory and open it with your Visual Studio.

### Older Version of Visual Studio
By default the `vcbuild.bat` can also generate solution for MSVC 2008 and newer versions, which changes in [Configure File](https://github.com/apiaryio/snowcrash/blob/master/configure#L193) have to be done accordingly. note that in order to compile the code you have to already installed [Visual C++ 2008 Feature Pack Release](http://www.microsoft.com/en-us/download/details.aspx?id=6922).

## Snow Crash Integration Tests
Snow Crash integrations tests are done using Cucumber and Aruba. You can find the tests features in the [features directory](https://github.com/apiaryio/snowcrash/tree/master/features).

In order to run the tests you need to have Ruby and `Bundle` gem installed on your systems:

1. [Install Ruby 1.9.3-p545](http://rubyinstaller.org/downloads/) (check `Add Ruby executable to your PATH` on the installation)

2. [Update RubyGems](https://rubygems.org/pages/download)

3. Use `Command Prompt` to install the `Bundle` gem

        > gem install bundle

4. Run the integration tests

        > vbuild.bat inttest

Note: You can use [ansicon](https://github.com/adoxa/ansicon/downloads) to enhance Cucumber output in the Command Prompt. 

Note: If you are running the tests manually using `bundle exec cucumber` make sure to set `ENV['PATH']` to include the directory with `snowcrash.exe` (done automatically using `vcbuild.bat inttest`). 