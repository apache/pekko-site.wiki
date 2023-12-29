This just highlights the diffs from https://github.com/apache/incubator-pekko-site/wiki/Pekko-Release-Process

The git repo that this doc refers to is https://github.com/apache/incubator-pekko-grpc

## Diffs
* Use Java 8 for this release
* When writing files to https://dist.apache.org/repos/dist/dev/incubator/pekko, prefix the dirs with `GRPC`, eg `GRPC-1.0.0-RC1`.
  * we don't want to confuse the Pekko gRPC 1.0.0-RC1 with the core 1.0.0-RC1
* Run the following sbt commands before sonatype publishing. The scala version will need to match the crossScalaVersions declared in the sbt files. The `!` is needed after the version number or it will not work. `codegen` is an sbt plugin and sbt will normally just publish scala 2.12 artifacts ([background](https://github.com/apache/incubator-pekko-grpc/pull/181)). 

```
sbt ++2.13.12! codegen/publishSigned
sbt ++3.3.1! codegen/publishSigned
```

### Gradle Plugin

* The Gradle Plugin is released using Gradle instead of sbt.
* Use Java 8 to run it
* With releases, we need to sign the jars, so you will need to set it up so that Gradle can find access your signing key. Use the same one as you use for the sbt part of the release.
* Set up your `~/.gradle/gradle.properties` file ([gradle docs](https://docs.gradle.org/current/userguide/signing_plugin.html#sec:signatory_credentials))
* You'll need to know the keyID of your gpg signing key (short form) and its password
* If you don't have a secring.gpg in your `.gnupg` folder - use this
```
gpg --keyring secring.gpg --export-secret-keys > ~/.gnupg/secring.gpg
```

The props you add to your `~/.gradle/gradle.properties` should look a bit like this:
```
signing.keyId=24875D73
signing.password=secret
signing.secretKeyRingFile=/Users/me/.gnupg/secring.gpg
```

Don't forget to fix the directory name to replace the `me` bit.

#### Steps
* Use `git status` to double check that you have no uncommitted files and check you have the right commit
* setup 2 environment variables with your Apache username and password
  * NEXUS_USER
  * NEXUS_PW
* cd gradle-plugin
* `./gradlew clean publish`
* The version number is derived using a call to sbt so the version should be based on the git tag that you added for the release
* If you are having trouble with the version derivation, add a `version.sbt` file in the parent directory (the root dir for this git project checkout).
```
ThisBuild / version := "1.0.0-RC1"
```
* Don't check in this file, it is a temporary workaround - and hopefully won't be needed at all.
* You will have to login to repository.apache.org to 'close' the 'staging repository' so that the jars are moved to the staging repo.
* Do not 'release' the 'staging repository' until the release vote passes.
* It should be dropped if the vote fails.