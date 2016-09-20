## Overview

The following page contains a draft proposal for future releases.  It may not be current or up-to-date.

Methods exist in GitHub for the project admin to plan releases by tagging pull requests or issues and assigning them to release milestones. However, the notes below include activity outside of pull requests.  A wiki page also allows others to participate in release planning.

### Status

The current proposal documents what has already been merged since the last release on 14-Sep-2016, [1.0.6](/scala/scala-xml/releases/tag/v1.0.6), and then suggests what to do with the open pull requests and issues.

As of 20-Sep-2016, there are

- 12 open pull requests, 
- 23 open issues, and
- master currently contains
  - 0 bug-fix pull requests,
  - 0 refactoring pull requests, and then
  - 0 administrative (build, doc, ...) pull requests.

### Discussion:

- [@ashawley](/ashawley): The motivation should be to reduce the risk and the scope of any possible regression by spreading changes across multiple releases, rather than including as much as possible in any single release.  Fewer bugs is good for users, and smaller releases are more sustainable for the maintainer.  For the next release, I propose adding to the existing changes 1 no-risk administrative pull requests, 2 bug-fix pull requests and 2 enhancements.  The functionality changes should only fix defects or make improvements that shouldn't introduce compatibility changes.  The other pull requests only modify the build.  I suggest the remaining open pull requests are pushed off to [1.0.8](/scala/scala-xml/issues?q=milestone:1.0.8) since they require further discussion and investigation.
  
## [1.0.6](/scala/scala-xml/releases/tag/v1.0.6)
 - Released on 20-Sep-2016
 - Administrative:
   - Requested Scala compiler update [versions.properties](/scala/scala/blob/2.12.x/versions.properties) to next release of scala-xml in [scala-dev/#227](/scala/scala-dev/issues/227) 
   - Close [#47](/scala/scala-xml/pull/47) Fixed for 1.0.6 in [#91](/scala/scala-xml/pull/91) instead for fixing [#45](/scala/scala-xml/pull/45)

## [1.0.7](/scala/scala-xml/issues?q=milestone:1.0.7)
- Administrative:
 - Bump version in build.sbt (last done in [c09fc07](/scala/scala-xml/commit/c09fc07))
 - After the release, ask Scala compiler to update [versions.properties](/scala/scala/blob/2.12.x/versions.properties) to next release of scala-xml
 - After the release, bump version for the next release.
  - Update crossScalaVersions to latest
  - Change mimaPreviousVersion in build.sbt to more recent scala-xml
- Merge?
 - Merge [#43](/scala/scala-xml/pull/43) Extract attributes from multiple elements [SI-9047](http://issues.scala-lang.org/browse/SI-9047)
 - Merge [#83](/scala/scala-xml/pull/83) Fix compiler warning introduced by [#59](/scala/scala-xml/pull/59)
 - Merge [#89](/scala/scala-xml/pull/89) `XMLEventReader` does not handle \&apos; properly fix [#72](/scala/scala-xml/pull/72)
 - Merge [#90](/scala/scala-xml/pull/90) Add config for minimizing tags in PrettyPrinter fix [#46](/scala/scala-xml/issue/46) 
 - Merge [#93](/scala/scala-xml/pull/93) Fix [#44](/scala/scala-xml/pull/44) Accept fifth-edition names [SI-9060](http://issues.scala-lang.org/browse/SI-9060)
- Close?
 - Close [#44](/scala/scala-xml/pull/44) Fixed by [#93](/scala/scala-xml/pull/93)
 - Close [#85](/scala/scala-xml/pull/85) Use [#89](/scala/scala-xml/pull/89) instead for fixing [#72](/scala/scala-xml/issue/72)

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

www.github.com/scala/scala-xml/milestones

www.github.com/scala/scala-xml/releases