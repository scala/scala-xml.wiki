## Overview

The following page contains a draft proposal for future releases.  It may not be current or up-to-date.

Methods exist in GitHub for the project admin to plan releases by tagging pull requests or issues and assigning them to release milestones. However, the notes below include activity outside of pull requests.  A wiki page also allows others to participate in release planning.

### Status

The current proposal documents what has already been merged since the last release on 14-Sep-2016, [1.0.6](/scala/scala-xml/releases/tag/v1.0.6), and then suggests what to do with the open pull requests and issues.

As of 12-Jul-2017, there are

- 6 open pull requests, 
- 22 open issues, and
- master currently contains
  - 3 enhancement
  - 6 bug-fix pull requests,
  - 2 refactoring pull requests, and then
  - 17 administrative (build, doc, ...) pull requests.

### Discussion:

- [@ashawley](/ashawley): The motivation should be to reduce the risk and the scope of any possible regression by spreading changes across multiple releases, rather than including as much as possible in any single release.  Fewer bugs is good for users, and smaller releases are more sustainable for the maintainer.  For the next release, the Scala.js is a big change for the library but it shouldn't affect JVM users.  I propose adding to the existing changes some low-risk administrative and bug-fix pull requests.  The functionality changes should only fix defects or make improvements that shouldn't introduce compatibility changes.  The other pull requests only modify the build.  I suggest the remaining open pull requests are pushed off to [1.0.8](/scala/scala-xml/issues?q=milestone:1.0.8) since they require further discussion and investigation.

## [1.0.7](/scala/scala-xml/issues?q=milestone:1.0.7)
- Administrative:
  - Merge [#141](/scala/scala-xml/pull/141) Bump version in build.sbt (last done in [c09fc07](/scala/scala-xml/commit/c09fc07))
  - After the release, ask Scala compiler to update [versions.properties](/scala/scala/blob/2.12.x/versions.properties) to next release of scala-xml
 - After the release, bump version for the next release.
  - Update crossScalaVersions to latest
  - Change mimaPreviousVersion in build.sbt to more recent scala-xml
- Merged
  - Merged [#83](/scala/scala-xml/pull/83) Fix compiler warnings in Scala 2.12
  - Merged [#89](/scala/scala-xml/pull/89) `XMLEventReader` does not handle \&apos; properly fix [#72](/scala/scala-xml/issues/72)
  - Merged [#90](/scala/scala-xml/pull/90) Add config for minimizing tags in PrettyPrinter fix [#46](/scala/scala-xml/issues/46) 
  - Merged [#93](/scala/scala-xml/pull/93) Fix [#44](/scala/scala-xml/pull/44) Accept fifth-edition names [SI-9060](http://issues.scala-lang.org/browse/SI-9060)
  - Merged [#102](/scala/scala-xml/pull/102) Revert imperative Utility.escape
  - Merged [#105](/scala/scala-xml/pull/105) Fix compiler warning introduced by [#59](/scala/scala-xml/pull/59)
  - Merged [#109](/scala/scala-xml/pull/109) Add Scala.js support fixes [#49](/scala/scala-xml/issues/49)
  - Merged [#112](/scala/scala-xml/pull/112) Disable JVM forking in test
  - Merged [#117](/scala/scala-xml/pull/117) Fix [#115](/scala/scala-xml/issues/115) NodeBuffer.toString
  - Merged [#119](/scala/scala-xml/pull/119) Fix [#118](/scala/scala-xml/issues/118) Scaladoc links to Scala standard library
  - Merged [#122](/scala/scala-xml/pull/122) Fix [#121](/scala/scala-xml/issues/121) Change default encoding in XML.save to UTF-8
  - Merged [#124](/scala/scala-xml/pull/124) Upgrade to SBT 0.13.13
  - Merged [#126](/scala/scala-xml/pull/126) Fix sbt exclude rule of compiler circular dependency
  - Merged [#127](/scala/scala-xml/pull/127) Update to Scala 2.12
  - Merged [#131](/scala/scala-xml/pull/131) Update Scala.js to 0.6.14
  - Merged [#132](/scala/scala-xml/pull/132) Enable caching in Travis builds
  - Merged [#133](/scala/scala-xml/pull/133) Revise changes to test suite for Scala.js
  - Merged [#134](/scala/scala-xml/pull/134) Update copyright for 2017
  - Merged [#136](/scala/scala-xml/pull/136) Fix lock contention by removing lazy val in MetaData.normalize
  - Merged [#137](/scala/scala-xml/pull/137) Updates to README
  - Merged [#139](/scala/scala-xml/pull/139) Updates to README
  - Merged [#143](/scala/scala-xml/pull/143) Remove unused imports for Scala 2.12 linting
  - Merged [#141](/scala/scala-xml/pull/144) Updates to README
  - Merged [#145](/scala/scala-xml/pull/145) Update build of version tags in Travis with sbt-scala-module
  - Merged [#146](/scala/scala-xml/pull/146) Fix scaladoc warnings for JDK
  - Merged [#148](/scala/scala-xml/pull/148) More warnings from Scala 2.12 warning
  - Merged [#150](/scala/scala-xml/pull/150) Convert uses of mutable.Stack to List vars
    - The following members are affected in the abstract class `scala.xml.parsing.FactoryAdapter`
      - `attribStack`
      - `hStack`
      - `tagStack`
      - `scopeStack`
    - Which also affects:
      - `scala.xml.parsing.NoBindingFactoryAdapter` implemented class
      - `scala.xml.factory.XMLLoader.adapter` static member
  - Merged [#153](/scala/scala-xml/pull/153) Update sbt-scala-module to 1.0.12
- Merge?
  - Merge [#43](/scala/scala-xml/pull/43) Extract attributes from multiple elements [SI-9047](http://issues.scala-lang.org/browse/SI-9047)
  - Merge [#110](/scala/scala-xml/pull/110) Add Scalacheck
  - Merge [#113](/scala/scala-xml/pull/113) Fix whitespace trim in Utility
  - Merge [#140](/scala/scala-xml/pull/140) Fix space insertion between entities
- Closed
  - Closed [#8](/scala/scala-xml/pull/8) CI integration
  - Closed [#44](/scala/scala-xml/pull/44) Fixed by [#93](/scala/scala-xml/pull/93)
  - Closed [#49](/scala/scala-xml/pull/44) Fixed by [#109](/scala/scala-xml/pull/109) need to publish Scala.js
  - Closed [#149](/scala/scala-xml/pull/149) Fix maven badges
  - Closed [#85](/scala/scala-xml/pull/85) Use [#89](/scala/scala-xml/pull/89) instead for fixing [#72](/scala/scala-xml/issue/72)
- Close?
  - Close [#118](/scala/scala-xml/pull/118) Fixed by [#119](/scala/scala-xml/pull/119)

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