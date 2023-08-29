### Some pain points

* One thing that came up for me on https://github.com/spack/spack/pull/39398: pathlib.purepath will construct a PureWindowsPath on windows and a PurePosixPath on linux, which was not sufficient for me because a pathlib.PurePosixPath("c:/...") is not considered absolute
* In general I think config can introduce posix-style paths into spack, which can form inconsistent paths when joined with relative paths constructed by spack. Consuming all config paths consistently has an appeal, which may require some form of validation to be attached to any config property that represents a path
* Likewise, env variables may introduce paths and handling them consistently may be challenging

* Harmen: What has changed since Windows support was added
  * e.g. decorators for path formatting
  * shutil seems ok with posix paths
  * and powershell
  * everywhere paths have been modified for windows, it was because it failed otherwise

* John: we could make it so all paths have to be entered as posix paths
  * Harmen, how does `.is_absolute` work?
  * FWIW constructing `PurePath` on Linux gives a `PurePosixPath`, and `c://root` is not considered absolute

* John: where can Windows-style paths come from
  * config
  * cli
  * concrete envs (external prefixes)
  * because there are limited places where a Windows-style path comes from, we could intercept all calls
    * e.g. raise an error and reject
    * 