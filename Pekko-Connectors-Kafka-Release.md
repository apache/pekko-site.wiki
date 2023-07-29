This just highlights the diffs from https://github.com/apache/incubator-pekko-site/wiki/Pekko-Release-Process

The git repo that this doc refers to is https://github.com/apache/incubator-pekko-connectors-kafka

## Diffs
* Use Java 8 for this release
* When writing files to https://dist.apache.org/repos/dist/dev/incubator/pekko, prefix the dirs with `CONNECTORS-KAFKA`, eg `CONNECTORS-KAFKA-1.0.0-RC1`.
  * we don't want to confuse the Pekko Connectors Kafka 1.0.0-RC1 with the core 1.0.0-RC1