This page is intended as a repository of knowledge I have accumulated making `conda` packages in this repository.  Please consult the documentation for [conda-build](https://docs.conda.io/projects/conda-build/en/stable/index.html) **before** using this document as it assumes you are already familiar with the basics of `conda` packaging.

## Python
### Build systems
- `pip` - In almost all cases, your recipe should call `pip` within the source tree of the Python package.  `pip` understands `setup.py` and `pyproject.toml` files and you should pass any additional arguments to the build through `pip`.
- `poetry` - This is a newer build system that is supposed to solve some of the many underlying issues with `pip`.  I have not used for any recipes in this repository yet, and I don't know how widely it is used in `conda-forge` and `bioconda`.  My previous experiences with it in Homebrew sometimes found that it was more difficult to integrate with external package managers.  However, this may be due to my lack of experience with it, and hopefully it integrates better with `conda` given that `conda` was originally designed to work with Python.
### Example recipes
- There are Python recipes in this repository but for any package on PyPI or in a source repository like GitHub that includes a `setup.py` or `pyproject.toml` file, you should use `grayskull pypi PACKAGE_NAME` to make the recipe automatically (you can supply a URL to source repository instead of a PyPI package name)
- Examples of recipes that collections of Python scripts rather than a proper package:
### General advice
- If you are making a Python package, please make sure to use a modern package building framework like [hatch](https://hatch.pypa.io/latest/) and follow the Python Packaging Authority [guidelines](https://packaging.python.org/en/latest/). Do not try to write your own `setup.py` (now seemingly deprecated?) or `pyproject.toml`.  Do not just make your "tool" a collection of scripts and some associated environment YAML  - if you make proper package, your users can install it with one line from `conda-forge` or `bioconda`!
- For tools you do not control which are just collections of scripts, it may take some trial and error to get all the right dependencies figured out.  Consider this an incentive to encourage the developers to package it properly!
- Every reasonable effort should be made to port Python 2 packages to Python 3.  Python 2 has been unsupported since 2020 and there is no justifiable reason to continue using it for any reason.  The `2to3` tool that ships with Python and generative AI tools like ChatGPT and GitHub Copilot can help with this process.  Packages that use native code (usually C/C++) to interact with the Python C API may require more work due to API differences between Python 2 and 3.
- Any Python package which is intended to be run as a CLI tool should have at least one `entrypoint` defined in the recipe.  This entry point should be defined in the `setup.py` or `pyproject.toml` so that `grayskull` can automatically add it to the recipe.  If you are developing the package, consider only use one `entrypoint` with subcommands instead of multiple `entrypoint` commands with different names - this will make the package easier to use, especially for things like [nf-core](https://nf-co.re).

## R
### Build systems
- The build system for R packages is the `R CMD INSTALL` command that is available as part of the base R system.  
### Example recipes
- For packages in CRAN, you should use `grayskull cran PACKAGE_NAME` to build the recipe automatically.  NOTE: as of this writing, there seems to be a [bug](https://github.com/conda/grayskull/issues/508) in `grayskull` that breaks making many CRAN packages.  For now you can use `conda skeleton cran PACKAGE_NAME`, but be aware that the `conda skeleton` command is deprecated and will be removed in a future release of `conda`.  This note will be updated when the bug is fixed!
- Example recipes for Bioconductor (not currently supported by `grayskull`):
- Example recipes for packages in GitHub (these should be submitted to CRAN/Bioconductor!):
### General advice
- If you are developing a tool in R, use the guidelines in https://r-pkgs.org (and the guidelines at https://contributions.bioconductor.org/index.html if it is a genomics/bioinformatics tool) to make it into a proper R package.  Do not just upload some R scripts - this will make your tool much easier to use.
- Package in CRAN and Bioconductor are constantly tested to make sure they work with the latest version of their dependencies, so you should rarely if ever have issues with dependency compatibility.

## C/C++/Objective-C/Fortran
### Build systems
- GNU `autotools` is a configuration system consisting of several tools designed to create a `Makefile` for use with GNU `make`.  
   - The `autoconf` tool takes as input a `configure.ac` (or the now deprecated `configure.in`) that is converted into a `configure` script.
   - The `automake` tool takes as input a `Makefile.am` and produces a `Makefile.in`.
   - The `configure` script produced by `autoconf` is used at build time to generate a `Makefile` from `Makefile.in`.
   - I consider this a purely legacy build system that no new project should ever use, and any actively maintained project should seek to migrate away from it as quickly as possible.  
   - It was designed to solve a set of problems that are almost wholly irrelevant to modern computing, such as support for a wide range of UNIX implementations other than Linux and macOS (such as various flavors of BSD and commercial UNIX systems) as well handling quirks for many obscure, niche hardware architectures that are now confined to hobbyist or legacy enterprise usage.     
   - It also has very poor support for native builds on Windows and this is unlikely to be improved.
- CMake is a configuration tool originally developed by Kitware for building VTK, but is now widely used in many other projects, particularly those that use C++.  It can generate output for several build tools include `make`, `ninja` and Visual Studio.
   - Legacy CMake has some cruft as well (nowhere near as bad as `autotools`), but as of version 3, is an excellent choice for a modern build system as it seamlessly supports Linux, macOS and Windows and has a well-designed system for finding dependencies.  
   - The default generator format on Linux and macOS is a `Makefile` for `make` and on Windows a `.vcxproj` file for Visual Studio.  You should use `ninja` as the target (specified with `-G Ninja`) on all OSes instead of these defaults, although there may be some corner cases where `.vcxproj` files may be needed on Windows.
   - CMake also provides CUnit, which can be used as a replacement for `make test` for simple unit testing of code.
- `meson` is one of newest configuration tools in widespread use for C/C++.  Like CMake it can target several different build tools, with the preferred and default target being `ninja`.  It has excellent cross platform support but because it is relatively new tool it may still have some limitations compared to CMake.
- GNU `make` is a build tool that actually calls the compiler.  Like `autotools`, I consider this a legacy tool as the Makefile syntax is hard to understand and filled with lots of cruft and support for Windows is very poor.  Unfortunately some developers try to hand write Makefiles, and this is arguably an even worse idea than using `autotools` to generate the Makefile
- `ninja` is a newer build tool that I consider a replacement of Make.  It has excellent support across Linux, macOS and Windows and integrates very nicely with both CMake and `meson`.  It is still a poor idea to hand write a Ninjafile, but this does not seem to happen as developers always seem to use `ninja` in conjunction with CMake or `meson`.
### Example recipes
- Example recipes using `autotools`:
- Example recipes using CMake:
- Example recipes using `meson`:
### General advice
- All of these languages are quite old and were created in an era in which package management was not a significant design consideration.  Compared to newer systems programming languages like Go and Rust, package management for C/C++/Objective-C/Fortran is not standardized and can be very challenging to deal with for new users.
- The compilers ship with several libraries used by most if not all programs built with them:
   - `libgcc` for the GCC API and `unwind` support
   - `libclang` for Clang API
   - `libunwind` for unwind support in Clang and Flang
   - `libstdc++` for GNU C++ standard library (usually used with GCC)
   - `libc++` for the LLVM C++ standard library (usually used with Clang)
   - `msvcrt` for the Microsoft Visual C++ Runtime (Windows only)
   - `libgfortran` for GNU Fortran standard library
   - `libflang` for the Flang Fortran standard library
   - `libojbc` for the Objective-C standard library
   - The C standard library is provided by `glibc` on Linux, `libSystem` on macOS and either `msvcrt` or `ucrt` (Universal C Runtime) on Windows.
- There are many different causes of build failures and I will only describe the most common ones here:
   - Missing headers: One of the most common cause of a build failure is that the compiler cannot find a header file.  The error will say that the compiler could not find a file ending in `.h` (C, C++, Objective-C), `.hpp` (C++) or `.f`/`.for`/other extensions starting with `.f` (Fortran).  
       - This occurs because the compiler only searches specific paths for header files.  These paths are:
          - The folder containing the source
          - The folders containing headers provided by the libraries shipped by the compiler (see above)
          - Default paths (on UNIX at least) include `/include` (consider deprecated on some systems), `/usr/include`, `/usr/local/include` (only on some systems), and the previous paths followed by an architecture-specific subfolder (such as `x86_64-linux`)
          - A path specified by flags `-I` or `-isystem`.  Conda predefines these flags with the `CFLAGS`, `CXXFLAGS` and `FFLAGS` environment variables, but these are sometimes ignored by build systems (especially `autotools`), or use different names.
       - As this problem is almost exclusively seen with hand written Makefiles or those generated by `autotools`, you'll sometimes have to manually inspect the Makefile to see where you can add compiler flags.  You can override default values in a Makefile by specifying the variable after the `make` call: `make CFLAGS=NEW_CFLAGS`, but do so with caution - you may need to add back some of the flags in the default values because they are needed to build properly!
   - Missing libraries at link time: This is very analagous to the issues with missing headers.  The error will say that the linker could not find a file like `-lLIBRARY_NAME`, where LIBRARY_NAME corresponds to some library without `lib` in the library (`libLIBRARY_NAME`).
       - This occurs because the compiler only searches specific paths for libraries.  These paths are:
          - The folders containing shared and static libraries provided by the libraries shipped by the compiler (see above)
          - Default paths (on UNIX at least) include `/lib` (consider deprecated on some systems), `/usr/lib`, `/usr/local/lib` (only on some systems), and the previous paths followed by an architecture-specific subfolder (such as `x86_64-linux`)
          - A path specified by the linker flag `-L`.  Conda predefines these flags with the `LDFLAGS` environment variable, but this is sometimes ignored by build systems (especially `autotools`), or uses different names.
       - As this problem is almost exclusively seen with hand written Makefiles or those generated by `autotools`, you'll sometimes have to manually inspect the Makefile to see where you can add linker flags.  You can override default values in a Makefile by specifying the variable after the `make` call: `make LDFLAGS=NEW_LDFLAGS`, but do so with caution - you may need to add back some of the flags in the default values because they are needed to build properly!
   - Missing libraries at run time: This error occurs when an executable is called from the CLI and returns error about `.so` (Linux),  `.dylib` (macOS) or `.dll` (Windows) files that could not be found.  This happens when the linker links to a shared library at link time, but the library cannot be found at run time.
       - The loader for native binaries on Linux and macOS will only search the same default paths search by linker (see above) and any paths defined in the `RPATH` string stored in the executable, unless the full path to the library is given.
       - The `-Wl,-rpath` (Linux and macOS) and `-Wl,-rpath-link` (Linux only) linker flags can be used to the linker to add additional search paths for shared libraries to the `RPATH`.  Conda automatically sets these flags in the `LDFLAGS` environment variable, but you may need to override this when calling `make` if that variable is ignored - see above for how to do this, and the caveats that come with overriding it.
    - Missing symbols:  This error occurs during linking - the linker will emit an error about `symbols not found` followed by a list of symbols and where they are needed.  This usually occurs for two different reasons:
       - The linker flags are missing a library specified by `-lLIBRARY_NAME` - this can be solved by adding the missing libraries to `LDFLAGS` (see above for how to do this if simply setting the environment variables doesn't work).
          - The order of the linker flags also matters - if `--as-needed` is set by default for the linker, all of the objects to be linked *must* be listed before any libraries to be linked - otherwise the linker will try to guess which symbols are needed and may guess wrong.
          - On occasion, stripping of unused symbols may also incorrectly remove symbol definitions that are actually needed.  If so, the binaries must not be stripped.
       - A header file which defines the symbols not been included - this can usually be solved by adding additional `#include` statements to the code, and most frequently occurs when a definition has been moved to a different header file, or a header file is no longer included by default to reduce compilation time.
       - In rare cases, the linker flag or `#include` statement is already included in the code but gated by conditional code (`if` statements) that is mistakenly being set to the wrong value during configuration.  Fixing this usually requires going through the build logs to figure out why the configuration is wrong, and can be very tedious depending on the complexity of the build system.
    - Duplicate symbols: This error occurs during linking - the linker complains about duplicate symbols or that a symbol is already defined.  The two most common causes of this are:
       - During the configuration process, the configuration tool (almost always `autotools`) checks if a symbol is defined, and if not, sets a variable that will tell the processor to use a definition provided with the tool.  If this configuration step returns the wrong value, the compiled object will contain a definition for a symbol that is also defined in one of the libraries linked by the linker.  The solution here is usually to make sure the configuration step runs correctly - on rare occasions the code always assume the definition is needed, in which case the code must be patched remove or comment out the conflicting definition.
       - The build files (almost always Makefiles) mistakenly link two objects which both define the same symbol within the same source tree.  If the definitions are actually the same, this can be solved by patching the code to delete the duplicate definitions and replace them with `extern` definitions which tell the linker to use the first definition of the symbol provided by the first object which contains the definition.   If the definitions are not the same, the code has to be patched so that the duplicate definitions and any code that calls those symbols is renamed.
       - This problem is typically seen in older code being linked with newer linkers - in recent versions, both GCC and LLVM have become much stricter about now allowing duplicate symbols as this avoids run time errors caused by ambiguous symbol resolution.
   - API incompatibility - these problems occur when a library that tool depends has change its API in a backwards incompatible manner.  Despite the complexity of the previous described problems, all of them can usually be solved with relatively simple changes to arguments to the build system or small patches to the source code.  In contrast, fixes for API incompatibility can range from minor tweaks to near total rewrites depending on the extent of changes.  Furthermore, supporting multiple mutually incompatible API versions can be become extremely complex.  In general, it is better to favor compatibility with the newest version of the API and only maintain backwards compatibility if it is convenient.  Unfortunately there is also no consistent strategy for fixing code to work with newer versions of an API - a combination of consulting the API documentation, generative AI and trial and error are the only real way to address this.

## Perl
### Build systems
- GNU `make` - One of the most popular options for building Perl packages is to write a Makefile.PL that uses modules like ExtUtils::MakeMaker or Module::Install to generate a `Makefile`.  Using this comes with the usual caveats about the limitations of Make, particularly if the module uses embedded native code (usually C or C++).
- `Module::Build` and `Module::Build::Tiny` - these modules are another popular choice for building Perl packages.  Unlike with GNU `make`, these Perl modules require no outside tools to run and are therefore arguably more portable.  The build process uses a Build.PL script to generate a `Build` Perl script that is called for the subsequence build steps.
### Example recipes
- There are many Perl recipes in this repository, but you should start your recipe with `conda skeleton cpan` and then clean it up to match the structure and formatting of the examples below.  Note that `conda skeleton` is considered deprecated and will eventually be removed from `conda`, but the CPAN support is supposed to be migrated to `grayskull`.  Until this is done `conda skeleton` is the only real option.
- Example recipe using Makefile.PL with no native code:
- Example recipe using Makefile.PL with native code:
- Example recipe using Build.PL with no native code:
- Example recipe using Build.PL with native code:
### General advice
- Note that like with Python, pure Perl packages should be `noarch`.  Unlike Python there is no specific `noarch` type - you should just use `noarch: generic`.
- It is rarely necessary to alter `CFLAGS`, `LDFLAGS`, and other build time variables, but when needed, they can be passed to `make` as described in the Advanced C/C++/Objective-C/Fortran Troubleshooting (LINK) section.
- Sometimes `conda skeleton cpan` will add modules to the `imports` key of the `test` section that cannot be imported which will result in test failures.  Resolving this can be tedious as it requires a system of trial and error to remove the invalid imports.  Hopefully this will be improved when CPAN support is added to `grayskull`.
- One of the tests that happens in the `import` test is to verify that the module version matches the package version.  For some reason in a few packages these versions do not match exactly - for example the package version might be 2.0 but the module version is just stored as 2.  This can be resolved by deleting the import tests if it's just a few imports, or in the more tedious case, copying the generated `test.pl` script from the `test_tmp` folder of the `conda build` output and deleting the version comparisons.  This `test.pl` needs to be placed in the recipe directory and the `test` section of the `meta.yaml` should be deleted so that the `test.pl` script is used instead.

## JDK languages (Java, Scala, Groovy, Clojure)
### Build systems
- JDK-based languages often ship their packages as `.jar` files that can be directly copied to `${PREFIX}/libexec/${PKG_NAME}` directory of the package, and then invoked using a wrapper script (provided by the upstream source or made in the recipe) that calls `java -jar PATH_TO_JAR`.
- Unlike the native languages or the major "scripting" languages (Python, Perl, Ruby, Lua), `conda` does not currently have infrastructure in place to package JDK dependencies, so when `.jar` files need to be built, they rely on other build tools to retrieve these dependencies, which are often bundled together into a single `.jar`.
- There are a number of different build systems currently used by different JDK languages:
   - Apache `ant`: This is purely a tool for building `.jar` files that does not do dependency fetching.  It is often used for tools with no dependencies other than the JDK, or paired with a dependency manager like `ivy` for packages to do have dependencies.
   - Apache `ivy`: This tool does not build packages but is used to fetch dependencies for them.  It is always paired with a built tool, often `ant`, but is also paired with other tools.
   - Apache `maven`: This tool handles both building `.jar` files and dependency fetching.  Some packages provide a wrapper (usually called `mvnw`) that fetches a specific version of `maven` instead of using the one provided by `conda-forge`.
   - `gradle`: This is one of the most popular alternatives to `maven` for an all in one build and dependency manager. 
   - `sbt`: A Scala alternative to `maven` and `gradle` which can build `.jar` files. 
   - `mill`: This build tool is presented as an alternative to `maven`, `gradle` and `sbt` for Scala projects.
   - `coursier`: This tool is used for dependency fetching primarily for Scala, making it similar to `ivy`.
   - `leiningen`: This tool is used for general package management in Clojure.  It is particularly useful for making "uberjars" that collect all the dependencies into a single `.jar`
   - `babashka`: This tool is small Clojure interpreter typically deployed as a native binary with GraalVM.  It used in some Clojure packages for various build tasks.
### Example recipes
### General advice
- Very few JDK packages interface with native code directly (even less so that the Python, Perl, Ruby and Lua), so most packages are technically `noarch`.  However, most JDK packages also require different wrapper scripts (shell scripts on macOS and Linux, batch files on Windows), which complicates determining if they are `noarch`.  NOTE: I am seeking to get clearer answers from `conda-forge` about this and will update this note when I do.
- Building `.jar` files rarely fails, but when it does, it usually because the package needs to be built with an older version of the JDK, typically an LTS release.  Currently the LTS versions that are actively supported are versions 11 and 17.
- A growing number of JDK packages are seeking to target native binaries using the `native-image` tool that is part of GraalVM.  This tool is able to build standalone native binaries that require no JDK and only dynamically link to `zlib`. The GraalVM infrastructure is not yet in `conda-forge` but I am hoping to add it.  The only tweak it requires is to add the argument `--native-compiler-options="-L${PREFIX}/lib"` to the arguments to `native-image` so `zlib` can be found on Linux.  Unfortunately the build system used from some packages does not provide any easy way to add this argument.  Ideally recipes should directly invoke `native-image` and just use the build system to get a unified `.jar`.

## NodeJS

## Ruby

## Lua

## .NET

## Shell scripts

## Go

## Rust

## D

## Haskell

## OCaml


