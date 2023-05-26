The workflows in this repository provide an easy way to build and distribute precompiled software to any Conda user during development and testing.  However, it is critical for the sustainability of software ecosystems that packages be submitted to upstream channels which are better equipped for long term software maintenance.

This is not intended to be a comprehensive guide to software distribution, just some basic explanations of how to prepare software (especially scientific software) for distribution on `conda-forge` and `bioconda`.  Both channels have more detailed documentation (LINKS) on the finer details.

* Your source code should be publicly available on a modern version control provider such as [GitHub](https://github.com).
* Your project should have at least one tagged release, and as changes are made further releases should be made.
* For languages which have a dedicated package manager, you should submit each release to their package repository, and your Conda recipe should download the source code archive from the repository instead of directly from GitHub (with some exceptions):

|Language|Type|Repository|Notes
|-|-|-|-
|Python|Interpreted/byte compiled|[PyPI](https://pypi.org)|
|R|Interpreted/byte compiled|[CRAN](https://cran.r-project.org),[Bioconductor](https://bioconductor.org)|
|Julia|Interpreted/byte compiled|https://juliapackages.com|
|Javascript (and derivatives)|Interpreted/byte compiled|https://www.npmjs.com|
|Perl|
|Ruby|
|Lua|
|JDK (Java, Scala, Groovy)|
|C|Compiled|N/A|Submit directly to Conda
|C++|Compiled|N/A|Submit directly to Conda
|Fortran|Compiled|N/A|Submit directly to Conda
|Objective-C|Compiled|N/A|Submit directly to Conda
|