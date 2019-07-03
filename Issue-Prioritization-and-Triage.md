## Triage process

### 1. Look for similar issues (closed or open)

* Generally all issues in the same category will be triaged by the same core developer, so this will hopefully make it easier to identify duplicate issues
* The issue may be closed and linked to a duplicate
* There is an issue disambiguation page at: https://github.com/spack/spack/wiki/Issue-Disambiguation

### 2. Choose the best possible name for the issue

### 3. Assign/change any tags

* E.g. sometimes people say that something is a bug when actually it's a feature request
* They may also add the `help wanted` and `good first issue` labels (see https://help.github.com/en/articles/helping-new-contributors-find-your-project-with-labels)

### 4. Request any additional pertinent information

* If the person doing the triaging feels there isn't sufficient information, then they may request more information before assigning the bug

### 5. Determine priority

* The priorities are: immediate, high, and low
  * "immediate" refers to issues that affect all Spack packages, or a large percentage of them (e.g. a bug that breaks all Autotools-based packages)
  * "high" and "low" are up to the discretion of whoever does the triage but generally reflects an estimation of (a) severity and (b) reproducibility
* Is it an issue with Spack core?
  * If a bug in Spack is preventing the build from proceeding, that significantly increases the priority
* Does it affect the package build, or does it affect modules?
  * If the package can build, that lowers the priority
* Does it affect one build or multiple?
* Is it a feature request or a true bug?
  * If we claim to do something and it doesn't work, that's a bug
  * If Spack doesn't claim to do something then it's a feature
* Is the issue reproducible?
  * If it can be reproduced on a stock docker ubuntu or fedora image, then that improves the priority
  * If there is a script to reproduce the error without doing installs, that improves the priority
* If there is a workaround (e.g. a config.yaml change) then that lowers priority
* If the reporter of the issue suggests a fix then that raises priority

### 6. Assign issue

* The assignee might not be immediately available to work on the issue.
