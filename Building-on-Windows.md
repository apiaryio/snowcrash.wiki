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

        > build\Debug\test-snowcrash.exe

## Visual Studio Express 2012
Step 7 (running `vcbuild.bat`) also generates the Snow Crash MSVS solution file - `snowcrash.sln`. You can find it inside the `snowcrash/build` directory and open it with your Visual Studio.
