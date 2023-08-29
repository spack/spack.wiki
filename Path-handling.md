*** Some pain points

* One thing that came up for me on https://github.com/spack/spack/pull/39398: pathlib.purepath will construct a PureWindowsPath on windows and a PurePosixPath on linux, which was not sufficient for me because a pathlib.PurePosixPath("c:/...") is not considered absolute
* In general I think config can introduce posix-style paths into spack, which can form inconsistent paths when joined with relative paths constructed by spack. Consuming all config paths consistently has an appeal, which may require some form of validation to be attached to any config property that represents a path
* Likewise, env variables may introduce paths and handling them consistently may be challenging

* Harmen: What has changed since Windows support was added
  * e.g. decorators for path formatting
  * shutil seems ok with posix paths
  * and powershell
  * everywhere paths have been modified for windows, it was because it failed otherwise