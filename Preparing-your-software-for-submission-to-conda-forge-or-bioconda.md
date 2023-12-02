The workflows in this repository provide an easy way to build and distribute precompiled software to any Conda user during development and testing.  However, it is critical for the sustainability of software ecosystems that packages be submitted to upstream channels which are better equipped for long term software maintenance.

This is not intended to be a comprehensive guide to software distribution, just some basic pointers on how to prepare software (especially scientific software) for distribution on `conda-forge` and `bioconda`.  Both channels have more detailed documentation (LINKS) on the finer details.

* Your source code should be publicly available on a modern version control provider such as [GitHub](https://github.com).
* Your project should have at least one tagged release, and as changes are made further releases should be made.
* For compiled languages which support dynamic linking, it should always be preferred over static linking.
* For C, C++, Fortran and Objective C, which do not have a dedicated build systems, use the more modern choices of CMake + ninja or meson + ninja instead of the legacy autotools + make or CMake + make systems.
* For languages which have a dedicated package manager, you should submit each release to their package repository, and your Conda recipe should download the source code archive from the repository instead of directly from GitHub (with some exceptions):

|Language|Type|Repository|Notes
|-|-|-|-
|Python|Interpreted/byte compiled|[PyPI](https://pypi.org)|
|R|Interpreted/byte compiled|[CRAN](https://cran.r-project.org), [Bioconductor](https://bioconductor.org)|
|Julia|Interpreted/byte compiled|[Julia Packages](https://juliapackages.com)|
|Javascript (and derivatives)|Interpreted/byte compiled|[NPM](https://www.npmjs.com)|
|Perl|Interpreted/byte compiled|[CPAN](https://www.cpan.org)|
|Ruby|Interpreted/byte compiled|[RubyGems](https://rubygems.org)|
|Lua|Interpreted/byte compiled|[LuaRocks](https://luarocks.org)|
|Shell|Interpreted|N/A|Submit directly to Conda
|JDK (Java, Scala, Groovy and others)|Byte compiled|[Maven Central Repository](https://central.sonatype.org)|
|.NET CLR (C#, F#)|Byte compiled|[NuGet](https://www.nuget.org)|
|C|Compiled|N/A|Submit directly to Conda
|C++|Compiled|N/A|Submit directly to Conda
|Fortran|Compiled|N/A|Submit directly to Conda
|Objective-C|Compiled|N/A|Submit directly to Conda
|Go|Compiled|[pkg.go.dev](https://pkg.go.dev)|Should still submit directly to Conda
|Rust|Compiled|[crates.io](https://crates.io/)|Should still submit directly to Conda
|D|Compiled|[Dub](https://code.dlang.org)|
|Swift|Compiled|N/A|The Swift compiler is not yet available in Conda
|Nim|Compiled|[Nimble](https://nimble.directory)|
|Zig|Compiled|[Aquila](https://aquila.red)|
|Haskell|Compiled|[Hackage](https://hackage.haskell.org)|
|Ocaml|Compiled|[OPAM](https://opam.ocaml.org/)|