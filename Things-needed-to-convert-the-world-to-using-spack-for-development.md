Here's my wishlist of features needed to convert everyone to using spack for development:

* More clarity on spack develop-- do I specify the spec/variants in the develop section or in the packages section? It seems to me that I would want to specify variants and such in the packages: section, and then just list the paths in develop.  
* I'd like a way to control where my develop build directories are placed within a build system that supports that workflow. This is needed to support git workflows where I have multiple builds out of the same directory, some of which may be based off of develop and therefore will have the same hash, and to avoid conflicts.
* I don't like that I need to modify my internal spack install path to a ridiculously long string in order to build packages that are compatible with a build cache.  Ideally I'd like some middle ground or workaround so that any user using spack could contribute packages to a build cache.
* buildcache symlinks need to be relocated as well, when it makes sense to do so.
* Iterative builds for things for cmake/autoconf/make need to be supported. Cmake is done, make should be done as well, what about autoconf?
* Some of our software build systems use our cluster resources in order to build things faster.  How can spack take advantage of this?
* Installing software from a spack binary package needs to be faster. Maybe spack could cache the binary/text locations where it needs to do replacements?
* When installing binary packages from a spack mirror, it's important that the user be provided with a prompt to "trust packages from this resource?" option.  It'd also be nice if there was a command line option to do the equivalent of "always-trust" when using build caches.