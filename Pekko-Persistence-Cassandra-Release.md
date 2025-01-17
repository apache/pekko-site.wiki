This just highlights the diffs from https://github.com/apache/pekko-site/wiki/Pekko-Release-Process

The git repo that this doc refers to is https://github.com/apache/pekko-persistence-cassandra

## Diffs
* Use Java 8 for this release
* Delete the target dir before creating the build. `sbt +clean` does not seem to delete the target/cassandra-bundle.jar file. https://github.com/apache/pekko-persistence-cassandra/issues/259
* When writing files to https://dist.apache.org/repos/dist/dev/pekko, prefix the dirs with `PERSISTENCE-CASSANDRA`, eg `PERSISTENCE-CASSANDRA-1.0.0-RC1`.
  * we don't want to confuse the Pekko Persistence Cassandra 1.0.0-RC1 with the core 1.0.0-RC1