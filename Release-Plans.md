## Overview

The following page contains a draft proposal for future releases.  It may not be current or up-to-date.

Methods exist in GitHub for the project admin to plan releases by tagging pull requests or issues and assigning them to release milestones. However, the notes below include activity outside of pull requests.  A wiki page also allows others to participate in release planning.

### Status

The current proposal documents what has already been merged since the last release on 24-July-2015, [1.0.5](/scala/scala-xml/issues?q=milestone:1.0.5), and then suggests what to do with the open pull requests and issues.

As of 21-Apr-2016, there are

- 10 open pull requests, 
- 20 open issues, and
- master already contains
  - 3 bug-fix pull request,
  - 2 refactoring pull requests, and then
  - 8 administrative (build, doc, ...) pull requests.

### Discussion:

- [@biswanaths](/biswanaths): The 1.0.6 release is proposed on 22-Apr-2016 in issue [#97](/scala/scala-xml/issues/97).
- [@ashawley](/ashawley): The motivation should be to reduce the risk and the scope of any possible regression by spreading changes across multiple releases, rather than including as much as possible in any single release.  Fewer bugs is good for users, and smaller releases are more sustainable for the maintainer.  For the next release, I proposed adding to the existing changes 1 low-risk pull requests, and 2 no-risk administrative pull requests.  The 2 functionality changes only fix defects, and shouldn't introduce compatibility changes.  The other pull requests only modify the test suite.  I suggest the remaining pull requests are pushed off to [1.0.7](/scala/scala-xml/issues?q=milestone:1.0.7) since they require further discussion and investigation.  I wrote this proposal and favor my own pull requests over others, so don't take my word on those.
  
## [1.0.6](/scala/scala-xml/issues?q=milestone:1.0.6) (as discussed in issue [#97](/scala/scala-xml/issues/97))
- Administrative:
 - Bump version in build.sbt (Already done in [c09fc07](/scala/scala-xml/commit/c09fc07))
 - Remove stale branch, [wip/jsuereth-use-module-plugin](/scala/scala-xml/wip/jsuereth-use-module-plugin)
 - Update crossScalaVersions to 2.11.8 from 2.11.7
 - Update crossScalaVersions to 2.12.0-M3 from 2.12.0-M1 and 2.12.0-M2
 - Change mimaPreviousVersion in build.sbt to more recent scala-xml than [1.0.1](/scala/scala-xml/issues?q=milestone:1.0.1)
 - Ask Scala compiler to update [versions.properties](scala/scala/blob/2.12.x/versions.properties) to next release of scala-xml
 - Post release, bump version for the next release.
- Already merged:
 - Merged [#67](/scala/scala-xml/pull/67) Travis container changes
 - Merged [#69](/scala/scala-xml/pull/69), [#70](/scala/scala-xml/pull/70), [#80](/scala/scala-xml/pull/80) README updates
 - Merged [#78](/scala/scala-xml/pull/78) Add more unit tests for [#43](/scala/scala-xml/pull/43)
 - Merged [#81](/scala/scala-xml/pull/81) Use NodeSeq.fromSeq
 - Merged [#84](/scala/scala-xml/pull/84) Remove final keyword from scala.xml.MetaData per FIXME
 - Merged [#59](/scala/scala-xml/pull/59) Exponential complexity in BasicTransformer fixing [#58](/scala/scala-xml/issue/58)
 - Merged [#87](/scala/scala-xml/pull/87) Enable SBT builds for Java 1.7 and 1.9
 - Merged [#88](/scala/scala-xml/pull/88) Unit test for verifying complexity in [#59](/scala/scala-xml/pull/59)
 - Merged [#91](/scala/scala-xml/pull/91) Empty xmlns attribute fixes [#45](/scala/scala-xml/issue/45)
 - Merged [#92](/scala/scala-xml/pull/92) Fix [#35](/scala/scala-xml/issue/35) OOM on malformed input 
- Close?
 - Close [#47](/scala/scala-xml/pull/47) Use [#91](/scala/scala-xml/pull/91) instead for fixing [#45](/scala/scala-xml/pull/45)

## [1.0.7](/scala/scala-xml/issues?q=milestone:1.0.7)
- Administrative:
  - Update crossScalaVersions to latest
  - Change mimaPreviousVersion in build.sbt to more recent scala-xml
- Merge?
 - Merge [#43](/scala/scala-xml/pull/43) Extract attributes from multiple elements [SI-9047](http://issues.scala-lang.org/browse/SI-9047)
 - Merge [#82](/scala/scala-xml/pull/82) Mute console output of test
 - Merge [#83](/scala/scala-xml/pull/83) Fix compiler warning introduced by [#59](/scala/scala-xml/pull/59)
 - Merge [#89](/scala/scala-xml/pull/89) XMLEventReader does not handle \&apos; properly fix [#72](/scala/scala-xml/pull/72)
 - Merge [#90](/scala/scala-xml/pull/90) Add config for minimizing tags in PrettyPrinter fix [#46](/scala/scala-xml/issue/46) 
 - Merge [#93](/scala/scala-xml/pull/93) Fix [#44](/scala/scala-xml/pull/44) Accept fifth-edition names [SI-9060](http://issues.scala-lang.org/browse/SI-9060)
- Close?
 - Close [#44](/scala/scala-xml/pull/44) Fixed by [#93](/scala/scala-xml/pull/93)
 - Close [#85](/scala/scala-xml/pull/85) Use [#89](/scala/scala-xml/pull/89) instead for fixing [#72](/scala/scala-xml/issue/72)

## Past releases

- [1.0.0](www.github.com/scala/scala-xml/issues?q=milestone%3A1.0.0)
- [1.0.1](www.github.com/scala/scala-xml/issues?q=milestone%3A1.0.1)
- [1.0.2](www.github.com/scala/scala-xml/issues?q=milestone%3A1.0.2)
- [1.0.3](www.github.com/scala/scala-xml/issues?q=milestone%3A1.0.3)
- [1.0.4](www.github.com/scala/scala-xml/issues?q=milestone%3A1.0.4)
- [1.0.5](www.github.com/scala/scala-xml/issues?q=milestone%3A1.0.5)

www.github.com/scala/scala-xml/milestones