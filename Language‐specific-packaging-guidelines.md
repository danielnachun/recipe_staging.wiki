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