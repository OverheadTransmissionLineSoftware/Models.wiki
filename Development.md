This is GitHub, so the invitation is always open to those who want to get involved!

## Build Setup
These libraries can be built using the following tools:
* Code::Blocks IDE
* Visual Studio 2015

See the [README](https://github.com/OverheadTransmissionLineSoftware/Models/blob/master/build/README.md) file in the build subdirectory for details.

## Documentation
All of the source code is documented using [Doxygen](http://doxygen.org). HTML pages can be generated to help view the code (classes, structs, functions, header files, etc) rather than traversing each individual source file.

Future efforts will be made to host the code documentation on a website, but for now local web pages can be generated using the doxygen. See the [README](https://github.com/OverheadTransmissionLineSoftware/Models/blob/master/docs/README.md) in the docs subdirectory for more details.

## Contributing Code
### Markup code
* Base from the 'master' branch
* Follow the [Google C++ Style Guidelines](https://google.github.io/styleguide/cppguide.html)
* Use *nix line endings for consistency
* Document the code using Doxygen markup

### Source Documentation
Run doxygen.
```
doxygen docs/doxygen_config
```
Correct any errors in the log file: `docs/doxygen.log`

### Unit Tests
* Build the test executable in the `test` directory.
* Ensure all tests pass, modifying expected test results if appropriate.

### Pull Request
Submit a pull request! Limit to one feature at a time.


Feel free to contact developer(s) with questions or remarks