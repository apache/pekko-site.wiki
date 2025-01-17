This just highlights the diffs from https://github.com/apache/pekko-site/wiki/Pekko-Release-Process

The git repo that this doc refers to is https://github.com/apache/pekko-sbt-paradox

## Diffs
* Use Java 8 for this release
* When writing files to https://dist.apache.org/repos/dist/dev/pekko, prefix the dirs with `SBT-PARADOX`, eg `SBT-PARADOX-1.0.0-RC1`.
  * we don't want to confuse the Pekko Sbt Paradox Plugin 1.0.0-RC1 with the core 1.0.0-RC1