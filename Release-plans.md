## Overview

The following page contains a draft proposal for future releases.  It may not be current or up-to-date.

Methods exist in GitHub for the project admin to plan releases by tagging pull requests or issues and assigning them to release milestones. However, the notes below include activity outside of pull requests.  A wiki page also allows others to participate in release planning.

### Status

The current proposal documents what has already been merged since the last release on 5-Apr-2019, [1.2.0](/scala/scala-xml/releases/tag/v1.2.0), and then suggests what to do with the open pull requests and issues.

As of 5-Apr-2019, there are

- 10 open pull requests, 
- 27 open issues, and
- master currently contains
  - 0 enhancements
  - 0 bug-fix pull requests,
  - 0 refactoring pull requests, and then
  - 3 administrative (build, doc, ...) pull requests.

### Discussion:

- [@ashawley](/ashawley): Previous releases tried to reduce the risk and the scope of any possible regression by spreading changes across multiple releases, rather than including as much as possible in any single release.  For the next release, we can entertain breaking compatability because a classpath defect with sbt and the compiler was fixed in sbt 1.1.2.  I propose fixing defects and making improvements, and compatibility changes will trigger a minor version increment.  More significant improvements will be delayed for a major version increment [2.0.0](/scala/scala-xml/issues?q=milestone:2.0.0).

## [2.0.0](/scala/scala-xml/issues?q=milestone:2.0.0)
- Administrative:
  - Bump version in build.sbt
- Closed
  - None
- Fix?
  - Secure parser settings, [#17](/scala/scala-xml/issue/17)
  - Unnecessary escape,  [#57](/scala/scala-xml/issue/57)
  - Reverse attribute order,  [#65](/scala/scala-xml/issue/65)
  - Apostrophe escaping,  [#167](/scala/scala-xml/issue/167)
- Merged
  - None
- Merge?
  - Merge [#110](/scala/scala-xml/pull/110) Add Scalacheck

## Past releases

- [1.0.0 release notes](/scala/scala-xml/releases/tag/v1.0.0)
  - [1.0.0 milestone](/scala/scala-xml/issues?q=milestone%3A1.0.0)
- [1.0.1 release notes](/scala/scala-xml/releases/tag/v1.0.1)
  - [1.0.1 milestone](/scala/scala-xml/issues?q=milestone%3A1.0.1)
- [1.0.2 release notes](/scala/scala-xml/releases/tag/v1.0.2)
  - [1.0.2 milestone](/scala/scala-xml/issues?q=milestone%3A1.0.2)
- [1.0.3 release notes](/scala/scala-xml/releases/tag/v1.0.3)
  - [1.0.3 milestone](/scala/scala-xml/issues?q=milestone%3A1.0.3)
- [1.0.4 release notes](/scala/scala-xml/releases/tag/v1.0.4)
  - [1.0.4 milestone](/scala/scala-xml/issues?q=milestone%3A1.0.4)
- [1.0.5 release notes](/scala/scala-xml/releases/tag/v1.0.5)
  - [1.0.5 milestone](/scala/scala-xml/issues?q=milestone%3A1.0.5)
- [1.0.6 release notes](/scala/scala-xml/releases/tag/v1.0.6)
  - [1.0.6 milestone](/scala/scala-xml/issues?q=milestone%3A1.0.6)
- [1.1.0 release notes](/scala/scala-xml/releases/tag/v1.1.0)
  - [1.1.0 milestone](/scala/scala-xml/issues?q=milestone%3A1.1.0)
- [1.1.1 release notes](/scala/scala-xml/releases/tag/v1.1.1)
  - [1.1.1 milestone](/scala/scala-xml/issues?q=milestone%3A1.1.1)
- [1.2.0 release notes](/scala/scala-xml/releases/tag/v1.2.0)
  - [1.2.0 milestone](/scala/scala-xml/issues?q=milestone%3A1.2.0)

www.github.com/scala/scala-xml/milestones

www.github.com/scala/scala-xml/releases