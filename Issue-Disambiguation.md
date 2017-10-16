Note: this is primarily intended for consumption by Spack developers.

This page was created with the intention of tracking common issues. There are a number of issues in Spack that are commonly the culprit when a user reports "I tried to build package X and encountered an error Y". We can keep track of the core issue for each problem here and use it to close issues that are redundant (or keep track of when they ought to be fixed).

* https://github.com/LLNL/spack/issues/5465: packageX requires packageY variant +foo, but spec asked for ~foo