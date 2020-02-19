# Setting up SG++ with Visual Studio Code
## Basic Setup
* Clone SG++ using commandline
* Open root folder in VSCode
* Install the following extensions
  * C/C++
  * cpplint
* Install [cpplint](https://github.com/cpplint/cpplint) and make sure it is on your $PATH

## Configuration
* Set formatter to format on save
  * ```
    "editor.formatOnSave": true
* Enable include sorting
  * ```
    "C_Cpp.clang_format_sortIncludes": true
## Building
* One of the following:
  * Manually call scons through the terminal
  * Add custom build task as shell command calling scons