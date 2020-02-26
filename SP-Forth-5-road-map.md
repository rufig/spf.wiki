## Background 

Why the next major version is required.

1. SP-Forth/4 cannot be full compatible with the current Forth-2012 standard, since it uses some words in the different notion (e.g. `REQUIRE`, see a [comment](https://github.com/rufig/spf/issues/4#issuecomment-458974900)).

2. Avoid delivery not compatible (or not supported) code.

## Possible changes for spf5 repository

1. Default source files encoding should be UTF-8.
2. Exclude non compatible or non actual files and directories. E.g. `devel` will be not compatible.
3. Eliminate mixed case in filenames.

Should we keep all the versions history and rewrite it, or start the repository from the scratch?

By starting from scratch we can change the source code formatting conventions. E.g. to use lower case.

#### Rewrite history options
  * Exclude <b>devel</b> and some other directories
  * Change files encode into UTF-8.
  * Change all file names into the lower case.


## Possible back-incompatible changes or improvements

* Standard notion of `REQUIRE` and `REQUIRED` ([by Forth-2012](https://forth-standard.org/standard/file/REQUIRED))
* By default, exit on error in command line (better for scripting); can be change by a command line option.
* Fix `POSTPONE` for immediate words (as they can be STATE-dependent).

## Possible options for back-compatibility

* Rename old `REQUIRE` and `REQUIRED` into `REQUIRE-WORD` and `REQUIRED-WORD`
* Command line option (and also ini-file, and any source file) "spf4 mode" (todo: particular list of the tweaks)

## Features and improvements (back-compatible)

* Quotations (the `[:` and `;]` words) in the core
* `[UNDEFINED]` and `[IF]` words in the core
* Fix `POSTPONE` and `[COMPILE]` for the standard words that are implemented as STATE-dependent immediate words
* Fix issue of `TEMP-WORDLIST` by support dynamic dictionaries (as union of code, data and header spaces).
* Some kind of case-insensitivity (as an option to turn on/off) in the core
* Obtain the default language (ru or en) for error messages from the environment.


## Road map

... to be continue ...
