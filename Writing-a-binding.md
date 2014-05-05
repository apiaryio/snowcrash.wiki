### Prerequisites

1. Make sure Snow Crash builds on your platform and that all tests are go
2. If needed, add Snow Crash' master branch to your binding's repository `git submodule add https://github.com/apiaryio/snowcrash.git`
 Always make sure to use the latest release on the branch `master`.

### Interface to wrap

1. Wrap API Blueprint AST - [Blueprint.h](https://github.com/apiaryio/snowcrash/blob/master/src/Blueprint.h)
2. Wrap the parser entry point - [snowcrash.h](https://github.com/apiaryio/snowcrash/blob/master/src/snowcrash.h)
3. Wrap the parser result, error, warning & source annotation [SourceAnnotation.h](https://github.com/apiaryio/snowcrash/blob/master/src/SourceAnnotation.h)

### Let us know

Add your binding to Snow Crash [README.md](https://github.com/apiaryio/snowcrash/blob/master/README.md) and submit a pull request.



