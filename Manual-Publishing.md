This repo is currently used to manually publish parts of the https://pekko.apache.org web site.
The aim is to automate the process. This is a temporaray workaround and these instructions are aimed as an aide-mémoire for
people who are experienced with this temporary process.

Publishing the Apache Pekko web site requires:

* Clone https://github.com/apache/incubator-pekko-site into a local directory.
* Check out the asf-staging branch.
* set an environment variable `$CODE_HOME` mapping to the parent directory of your incubator-pekko checkouts 

## incubator-pekko
* In `incubator-pekko` repo, run
```
sbt unidoc docs/paradox
# next line requires Java 11 or above
sbt -Dpekko.genjavadoc.enabled=true Javaunidoc/doc
```
* Go back to your local copy of `incubator-pekko-site` and run
```
mkdir -p content/docs/pekko/current/
mkdir -p content/api/pekko/current/
mkdir -p content/japi/pekko/current/
```
* Remain in `incubator-pekko-site` and run
```
cp -r $CODE_HOME/incubator-pekko/docs/target/paradox/site/main/* content/docs/pekko/current/
cp -r $CODE_HOME/incubator-pekko/target/scala-2.13/unidoc/* content/api/pekko/current/
cp -r $CODE_HOME/incubator-pekko/target/javaunidoc/* content/japi/pekko/current/
```

## incubator-pekko-http
* In `incubator-pekko-http` repo, run
```
sbt unidoc docs/paradox
# next line requires Java 11 or above
sbt -Dpekko.genjavadoc.enabled=true Javaunidoc/doc 
```
* Go back to your local copy of `incubator-pekko-site` and run
```
mkdir -p content/docs/pekko-http/current/
mkdir -p content/api/pekko-http/current/
mkdir -p content/japi/pekko-http/current/
```
* Remain in `incubator-pekko-site` and run
```
cp -r $CODE_HOME/incubator-pekko-http/docs/target/paradox/site/main/* content/docs/pekko-http/current/
cp -r $CODE_HOME/incubator-pekko-http/target/scala-2.13/unidoc/* content/api/pekko-http/current/
cp -r $CODE_HOME/incubator-pekko-http/target/javaunidoc/* content/japi/pekko-http/current/
```
## incubator-pekko-grpc
* In `incubator-pekko-grpc` repo, run
```
sbt unidoc docs/paradox
```
* Go back to your local copy of `incubator-pekko-site` and run
```
mkdir -p content/docs/pekko-grpc/current/
mkdir -p content/api/pekko-grpc/current/
```
* Remain in `incubator-pekko-site` and run
```
cp -r $CODE_HOME/incubator-pekko-grpc/docs/target/paradox/site/main/* content/docs/pekko-grpc/current/
cp -r $CODE_HOME/incubator-pekko-grpc/target/scala-2.12/unidoc/* content/api/pekko-grpc/current/
```

## incubator-pekko-management
* In `incubator-pekko-management` repo, run
```
sbt unidoc docs/paradox
```
* Go back to your local copy of `incubator-pekko-site` and run
```
mkdir -p content/docs/pekko-management/current/
mkdir -p content/api/pekko-management/current/
```
* Remain in `incubator-pekko-site` and run
```
cp -r $CODE_HOME/incubator-pekko-management/docs/target/paradox/site/main/* content/docs/pekko-management/current/
cp -r $CODE_HOME/incubator-pekko-management/target/scala-2.12/unidoc/* content/api/pekko-management/current/
```

## incubator-pekko-samples
* In `incubator-pekko-samples` repo, run
```
cd docs-gen
sbt paradox
```
* Go back to your local copy of `incubator-pekko-site` and run
```
mkdir -p content/docs/pekko-samples/current/pekko-sample-fsm-java
mkdir -p content/docs/pekko-samples/current/pekko-sample-fsm-scala
mkdir -p content/docs/pekko-samples/current/pekko-sample-kafka-to-sharding-scala
mkdir -p content/docs/pekko-samples/current/pekko-sample-sharding-java
mkdir -p content/docs/pekko-samples/current/pekko-sample-sharding-scala
mkdir -p content/docs/pekko-samples/current/pekko-sample-persistence-java
mkdir -p content/docs/pekko-samples/current/pekko-sample-persistence-scala
mkdir -p content/docs/pekko-samples/current/pekko-sample-cluster-java
mkdir -p content/docs/pekko-samples/current/pekko-sample-cluster-scala
mkdir -p content/docs/pekko-samples/current/pekko-sample-distributed-data-java
mkdir -p content/docs/pekko-samples/current/pekko-sample-distributed-data-scala
mkdir -p content/docs/pekko-samples/current/pekko-sample-distributed-workers-scala

cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-fsm-java/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-fsm-java/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-fsm-scala/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-fsm-scala/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-kafka-to-sharding-scala/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-kafka-to-sharding-scala/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-sharding-java/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-sharding-java/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-sharding-scala/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-sharding-scala/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-persistence-java/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-persistence-java/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-persistence-scala/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-persistence-scala/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-cluster-java/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-cluster-java/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-cluster-scala/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-cluster-scala/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-distributed-data-java/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-distributed-data-java/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-distributed-data-scala/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-distributed-data-scala/
cp -r $CODE_HOME/incubator-pekko-samples/docs-gen/pekko-sample-distributed-workers-scala/target/paradox/site/main/* content/docs/pekko-samples/current/pekko-sample-distributed-workers-scala/
```

## Publish website 
* Perform `git add` on the affected files and `git commit`.
* Perform `git push`.
* After a few minutes review https://pekko.staged.apache.org and make sure the appropriate changes are present.
* Once the site has been approved checkout the asf-site branch.
* Perform `git rebase asf-staging` followed by `git push`.
* After a few minutes verify that https://pekko.apache.org has the correct changes.

## Background
This approach is based on the support for publishing sites provided by INFRA team. See [.asf.yaml features](https://cwiki.apache.org/confluence/display/INFRA/git+-+.asf.yaml+features) documentation.

This approach is based on the Apache Flume process, see [How to Release - Update the Web Site](https://cwiki.apache.org/confluence/display/FLUME/How+to+Release#HowtoRelease-Updatethewebsite).