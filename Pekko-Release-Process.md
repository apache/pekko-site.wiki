This is early stages drafting a proposal for releasing Pekko.

The release is managed by a Release Manager (a human) and involves building and deploying artifacts (including generating SHA digests and PGP signatures for them). Emails must be sent to Apache mailing lists and a vote arranged. In fact 2 votes, one among the Pekko community and if that passes, we must organise a vote among the Apache Incubator community.

Only after passing the 2 votes can the release be finalised. This involves moving the release artifacts to official Apache release repo (from the staging repo). We also need to release the Maven artifacts. The Pekko web site must be updated to include links to download the release. Emails are also sent out announcing the release.

## Relevant Reading
- https://www.apache.org/legal/release-policy.html
- https://incubator.apache.org/guides/releasemanagement.html

# Agree to start the Release Process

- Pekko dev mailing list

# Build Prerequisites

- There might be a Docker image created but please don't remove the instructions not related to Docker
    - it is useful for people to understand how to do the build even if it is partially encapsulated in a Docker image
- Install Java JDKs 8 and 11 (both needed). Use JDK 11 as the default when building.
    - If the build fails because Java 8 can't be found, set JAVA_8_HOME environment variable
- Install [sbt](https://www.scala-sbt.org/)
- Install [GraphViz](https://graphviz.gitlab.io/download/) - version 2.26 or newer required

## GPG

- Use a gpg key that has your 'apache.org' email address associated with it.
- There is a good write up about how GPG is set up for doing releases at https://github.com/sbt/sbt-ci-release#gpg
- Export your public key and add it to https://github.com/apache/incubator-pekko/blob/main/KEYS

## sbt setup

- add your Apache credentials to `$HOME/.sbt/1.0/sonatype.sbt`

Something like:
```
credentials += Credentials("Apache Nexus Repository Manager",
        "repository.apache.org",
        "apache-username",
        "apache-password")
```

# Build the Source Release (Candidate)

- use `git status` to ensure you are using the 'main' branch and have no uncommitted file changes
- git tag - eg `v1.0.0-rc1`
- `sbt "set ThisBuild / version := \"1.0.0\"; sourceDistGenerate"`
- The generated files will appear in `target/dist` directory
- Use `gpg -ab` to generate `.asc` signatures. You may need to use the `--default-key <SECRET_KEY_ID>` option.
- add the files to svn - https://dist.apache.org/repos/dist/dev/incubator/pekko (create a dir named after the RC version, eg `1.0.0-rc1`).
    - we should have a basic readme file (probably with very similar contents to the email used to initiate the vote on the release, see below)
    - KEYS (copied from https://github.com/apache/incubator-pekko/blob/main/KEYS - make sure release manager's public key is in the file)
    - incubating-pekko-src-1.0.0-20230527.zip
    - incubating-pekko-src-1.0.0-20230527.zip.asc
    - incubating-pekko-src-1.0.0-20230527.zip.sha256
    - incubating-pekko-src-1.0.0-20230527.zip.sha512
    - incubating-pekko-src-1.0.0-20230527.tgz
    - incubating-pekko-src-1.0.0-20230527.tgz.asc
    - incubating-pekko-src-1.0.0-20230527.tgz.sha256
    - incubating-pekko-src-1.0.0-20230527.tgz.sha512

# Deploy the jars to Apache Maven Repository (staging)
- we are not yet releasing, we are just staging the jars for later release
- use `git status` to ensure you are using the 'main' branch and have no uncommitted file changes
- `sbt "set ThisBuild / version := \"1.0.0\"; +publishSigned"`
- before proceeding to the Sonatype upload, please check the output from the `publishSigned` run
    - there might be plenty of warnings about scaladoc but check to see if there were issues with graphviz calls
    - if you have graphviz errors, you should check that you have an up to date version installed
    - if you continue to have graphviz issues, please contact the Pekko dev list before proceeding
- be very careful with the [sbt-sonatype](https://github.com/xerial/sbt-sonatype) calls
    - we cannot do a full release until the votes pass
    - `sonatypeRelease` and `sonatypeBundleRelease` are the commands that MUST NOT be used
- `sbt "sonatypePrepare; sonatypeBundleUpload; sonatypeClose"`

# Organise Pekko review and vote
- basically an email to Pekko dev list
- should formalise the content of the email
- includes git tag and git commit id
- links to the source dist directory (https://dist.apache.org/repos/dist/dev/incubator/pekko)
- include the release notes (draft at https://cwiki.apache.org/confluence/display/PEKKO/Pekko+Core+Release+Notes)
    - include the contents as opposed to linking to the URL
- general instructions on what to verify in the source dist (example in https://lists.apache.org/thread/pw3nw95nvdplqt10x75wx15bhs6qbwhr)
- details about the Maven staged jars and how to construct a resolver for sbt (maybe also mvn)
- basic details about the voting process and the date/time of when the vote ends

# If Pekko Vote Fails
- delete the RC files in https://dist.apache.org/repos/dist/dev/incubator/pekko/1.0.0-rc1
- use https://repository.apache.org/ UI to remove the staged jars
- respond to the email thread announcing the result

# Apache Incubator vote
- similar to the Pekko dev vote
- email the incubator general list to discuss the release (include link to the Pekko dev vote thread)
- after a day or 2, start a vote thread - that email is very similar to the initial email to the pekko dev list

# If Incubator Vote Fails
- basically same steps as if the Pekko vote fails

# Complete the Release
- add git tag, 'v1.0.0'
- move the files from https://dist.apache.org/repos/dist/dev/incubator/pekko to https://dist.apache.org/repos/dist/release/incubator/pekko
    - ideally use `svn mv`
- once this is committed to svn, you should receive an automated email from `no-reply@reporter.apache.org` with a link to `https://reporter.apache.org/addrelease.html?pekko` or something like that
    - follow that link and record the release and the date - prefix the release, eg 'Pekko 1.0.0'
    - we will have a 'Pekko HTTP 1.0.0' in due course so we need to differentiate them
- use https://repository.apache.org/ UI to release the staged jars
- update the download page in https://github.com/pjfanning/incubator-pekko-site and [publish](https://github.com/apache/incubator-pekko-site/wiki/Manual-Publishing) the updated pages
    - we need to match the contents of other Apache project download pages
    - https://poi.apache.org/download.html (one example)
    - note the links to the release files are of this format: https://www.apache.org/dyn/closer.lua/poi/release/src/poi-src-5.2.3-20220909.zip
        - see https://www.apache.org/legal/release-policy.html#host-GA
    - the page this returns shows links to https://dlcdn.apache.org/poi/release/src/poi-src-5.2.3-20220909.zip
    - we will need to play around with variants of these URLs to see what way our release files are exposed
    - the files that we add to https://dist.apache.org/repos/dist/release/incubator/pekko will automatically be copied to https://dlcdn.apache.org
- send emails to Pekko users and dev lists - use a subject like `[ANNOUNCE] Apache Pekko 1.0.0 released`
- also to [Incubator General list](https://lists.apache.org/list.html?general@incubator.apache.org)
- also to [Apache Announce list](https://lists.apache.org/list.html?announce@apache.org)
    - this list is curated and don't be surprised if they bounce it back to you requesting fixes

