# Background

{poorman} is a grammar of data manipulation, providing a consistent set of verbs that help you solve the most common data manipulation challenges:

* `select()` picks variables based on their names.
* `mutate()` adds new variables that are functions of existing variables.
* `filter()` picks cases based on their values.
* `summarise()` reduces multiple values down to a single summary.
* `arrange()` changes the ordering of the rows.

# Related Work

{poorman} is a package that unapologetically attempts to recreate the [{dplyr}](https://dplyr.tidyverse.org/) API in a dependency free way using only {base} R. {poorman} is still under development and doesn’t have all of {dplyr}’s functionality but what is considered the "core" functionality is included. The idea behind {poorman} is that a user should be able to take a {dplyr} based script and run it using {poorman} without any hiccups.

# Details of your coding project

The current set of features still to be developed for {poorman} can be viewed in the [features list](https://github.com/nathaneastwood/poorman/issues?q=is%3Aopen+is%3Aissue+label%3A%22feature+request%22). It is entirely possible that by the time this project starts, some of these features may have been handled by the package author or other contributors, however it is not expected that all of these features will have been implemented. As this list is always evolving, the student will be expected to agree on a set of features from this list with the mentors near to the start date.

All code written for this project should be fully documented using [{roxygen2}](https://roxygen2.r-lib.org) and fully tested using [{tinytest}](https://github.com/markvanderloo/tinytest). Tests should ideally aim to replicate the testing done by {dplyr}, though depending on the implementation it may require custom tests as well.

# Expected impact

If successful, {poorman} will be closer to its goal of being able to run {dplyr} scripts without the need to have {dplyr} installed. The aim is for the student to contribute enough code to release a new version of {poorman} on CRAN.

# Mentors

* EVALUATING MENTOR: Nathan Eastwood, nathan.eastwood@icloud.com. Nathan is the author of {poorman} and has been coding in R since 2009.
* Co-mentor: Justin Shea, justin.shea@gmail.com

# Tests

TBC

# Solutions of tests

Students, please post a link to your test results here.

| S No.  | STUDENT NAME | GITHUB PROFILE | TEST RESULTS LINK |
| ------ | ------------ | -------------- | ----------------- |
| 1      |              |                |                   |