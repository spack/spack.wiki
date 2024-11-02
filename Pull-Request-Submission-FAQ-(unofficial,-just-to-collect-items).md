# Pull Request Submission FAQ (unofficial, just to collect items)

This page was started by @bernhardkaindl after discussion on clarifications for pull requests.

It is only created to collect ideas and is not official. The answers may be incorrect!

<details><summary><h2>Can anyone submit a pull request?</h2></summary>
Yes, as long as you agree to dual-license your contribution as Apache-2.0 OR MIT
and prefix new files with this header:

```py
# Copyright 2013-2024 Lawrence Livermore National Security, LLC and other
# Spack Project Developers. See the top-level COPYRIGHT file for details.
#
# SPDX-License-Identifier: (Apache-2.0 OR MIT)
```
For details, see
https://github.com/spack/spack/blob/develop/COPYRIGHT
</details><details><summary><h2>
Which code format shall I use?
</h2></summary>

All python code in `spack` is always formatted using:
- black: https://github.com/psf/black (opinionated formatter)
- isort: sorts includes
- mypy: static type analysis

Black is a PEP 8 compliant opinionated formatter in the style of:
"Any color you like, as long as it's black" (and there is only one black).

The line length is configured in `pyproject.toml`, so black will automatically use it.

To run all automatic checks and fixes, you can do
spack style --fix

</details>






