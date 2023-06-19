This is a draft process for releasing Apache Pekko. We will flesh out the process as we go through our first RCs.

The release is managed by a Release Manager (a human) and involves building and deploying artifacts (including generating SHA digests and PGP signatures for them). Emails must be sent to Apache mailing lists and a vote arranged. In fact 2 votes, one among the Pekko community and if that passes, we must organise a vote among the Apache Incubator community.

Only after passing the 2 votes can the release be finalised. This involves moving the release artifacts to official Apache release repo (from the staging repo). We also need to release the Maven artifacts. The Pekko web site must be updated to include links to download the release. Emails are also sent out announcing the release.

## Relevant Reading
- https://www.apache.org/legal/release-policy.html
- https://incubator.apache.org/guides/releasemanagement.html

## Proposed Changes
- it has been suggested that future releases use 'RC' instead of 'rc' in the Release Candidate version name (ie '-RC2' instead of '-rc2')
   - so far, the minor disagreement about capital letters does not appear to be enough reason to cancel the '1.0.0-rc1' candidate voting
   - The document has been updated to reflect that RC should be used since it is the standard naming convetion
   for Scala/Pekko OS libraries.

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
- git tag - eg `v1.0.0-RC1`
- `sbt "set ThisBuild / version := \"1.0.0-RC1\"; sourceDistGenerate"`
- The generated files will appear in `target/dist` directory
- Use `gpg -ab` to generate `.asc` signatures. You may need to use the `--default-key <SECRET_KEY_ID>` option.
- add the files to svn - https://dist.apache.org/repos/dist/dev/incubator/pekko (create a dir named after the RC version, eg `1.0.0-RC1`).
    - we've been asked to leave the KEYS file in the root folder as it applies to all releases
    - KEYS (copied from https://github.com/apache/incubator-pekko/blob/main/KEYS - make sure release manager's public key is in the file)
    - 1.0.0-RC1/RELEASE_NOTES-1.0.0.txt (draft at https://cwiki.apache.org/confluence/display/PEKKO/Pekko+Core+Release+Notes)
    - 1.0.0-RC1/incubating-pekko-src-1.0.0-RC1-20230527.zip
    - 1.0.0-RC1/incubating-pekko-src-1.0.0-RC1-20230527.zip.asc
    - 1.0.0-RC1/incubating-pekko-src-1.0.0-RC1-20230527.zip.sha256
    - 1.0.0-RC1/incubating-pekko-src-1.0.0-RC1-20230527.zip.sha512
    - 1.0.0-RC1/incubating-pekko-src-1.0.0-RC1-20230527.tgz
    - 1.0.0-RC1/incubating-pekko-src-1.0.0-RC1-20230527.tgz.asc
    - 1.0.0-RC1/incubating-pekko-src-1.0.0-RC1-20230527.tgz.sha256
    - 1.0.0-RC1/incubating-pekko-src-1.0.0-RC1-20230527.tgz.sha512

# Deploy the jars to Apache Maven Repository (staging)
- we are not yet releasing, we are just staging the jars for later release
- use `git status` to ensure you are using the 'main' branch and have no uncommitted file changes
- Use JDK 11 when running these sbt commands
- `sbt "set ThisBuild / version := \"1.0.0-RC1\"; +publishSigned"`
- before proceeding to the Sonatype upload, please check the output from the `publishSigned` run
    - there might be plenty of warnings about scaladoc but check to see if there were issues with graphviz calls
    - if you have graphviz errors, you should check that you have an up to date version installed
    - if you continue to have graphviz issues, please contact the Pekko dev list before proceeding
- be very careful with the [sbt-sonatype](https://github.com/xerial/sbt-sonatype) calls
    - we cannot do a full release until the votes pass
    - `sonatypeRelease` and `sonatypeBundleRelease` are the commands that MUST NOT be used
- `sbt "sonatypePrepare; sonatypeBundleUpload; sonatypeClose"`

# Organise Pekko review and vote
- basically an email to dev@pekko.apache.org list
- this is based on https://lists.apache.org/thread/v1cw3rtkwbysl2n606n4rqchf7k0x4f4 and https://lists.apache.org/thread/05g171bk4k08krhvrs46v6hym7lrnc4j
```
Subject: [VOTE] Release Apache Pekko(incubating) 1.0.0-RC1

Hello Pekko Community,

This is a call for a vote to release Apache Pekko(incubating) version 1.0.0-RC1.

The discussion thread:

<insert lists.apache.org link here>

The release candidate:

https://dist.apache.org/repos/dist/dev/incubator/pekko/1.0.0-RC1/

This release has been signed with a PGP key available here:

https://dist.apache.org/repos/dist/dev/incubator/pekko/1.0.0-RC1/KEYS

Release Notes:

https://dist.apache.org/repos/dist/dev/incubator/pekko/1.0.0-RC1/RELEASE_NOTES_1.0.0.txt

Git branch for the release:

https://github.com/apache/incubator-pekko/tree/v1.0.0-RC1
Git commit ID: <insert ID here> 

Please download, verify, and test.

We have also staged jars in the Apache Nexus Repository. These were built with the same code
as appears in this Source Release Candidate. We would appreciate if users could test with these too.
If anyone finds any serious problems with these jars, please also notify us on this thread.

https://repository.apache.org/content/groups/staging/org/apache/pekko/

In sbt, you can add this resolver.

resolvers += "Apache Pekko Staging" at "https://repository.apache.org/content/groups/staging"


The VOTE will pass if we have more positive votes than negative votes and there must be a minimum of 3 positive votes.
Anyone voting in favour of the release, could you please provide a list of the checks you have done?
The vote will be left open until <insert date/time here>.

[ ] +1 approve
[ ] +0 no opinion
[ ] -1 disapprove with the reason

To learn more about Apache Pekko, please see https://pekko.apache.org/

Checklist for reference:

[ ] Download links are valid.
[ ] Checksums and signatures.
[ ] LICENSE/NOTICE files exist
[ ] No unexpected binary files
[ ] All source files have ASF headers
[ ] Can compile from source

To compile from the source, please refer to:

https://github.com/apache/incubator-pekko/blob/main/README.md#building-from-source

Some notes about verifying downloads can be found at:

https://pekko.apache.org/download.html#verifying-downloads


Here is my +1.

Thanks,

XXXXXXX (Apache Pekko PPMC member)

```
- include the release notes (draft at https://cwiki.apache.org/confluence/display/PEKKO/Pekko+Core+Release+Notes)
    - include the contents as opposed to linking to the URL
- details about the Maven staged jars and how to construct a resolver for sbt (maybe also mvn)
- basic details about the voting process and the date/time of when the vote ends

# Pekko Vote Rules
- anyone can vote
- if we have more approvals than disapprovals, the vote passes
- we need a minimum of 3 approvals (as long we have more approvals than disapprovals), eg 3 +1s and 2 -1s is a vote for release
- the vote can be cancelled by the Release Manager if there is a serious flaw found in the release candidate

# If Pekko Vote Fails
- delete the RC files in https://dist.apache.org/repos/dist/dev/incubator/pekko/1.0.0-RC1
- use https://repository.apache.org/ UI to remove the staged jars
- respond to the email thread announcing the result

# Apache Incubator vote
- similar to the Pekko dev vote
- email the incubator general list to discuss the release (include link to the Pekko dev vote thread)
- after a day or 2, start a vote thread - that email is very similar to the vote email to the Pekko dev list (include link to the Pekko dev vote thread)

# If Incubator Vote Fails
- basically same steps as if the Pekko vote fails

# Build the Release
- add git tag 'v1.0.0' to the same commit as the accepted RC
- ensure that this tag is what you have checked out and that you have no uncommitted changes locally
- Rebuild the Source Release but with version 'v1.0.0' and add them to https://dist.apache.org/repos/dist/dev/incubator/pekko/1.0.0 (leave the 1.0.0-RC1 folder there too so that people can compare them)
     - the steps are the same as when we built the RC (see above)
- Deploy the jars to Apache Maven Repository (staging) building with version 'v1.0.0'
     - leave the 1.0.0-RC1 files in staging for comparison
     - the steps are the same as when we deployed the RC (see above)
     - again, do not complete the Maven release yet
- email the Pekko dev thread to say that release artifacts are staged and invite users to double check that they match the RC artifacts
- Leave the 1.0.0 artifacts up for 3 business days so that the community can verify that they match the latest
    succesfully voted RC artifact

# Complete the Release
- move the release files from https://dist.apache.org/repos/dist/dev/incubator/pekko/1.0.0 to https://dist.apache.org/repos/dist/release/incubator/pekko
    - ideally use `svn mv`
- remove the RC files from https://dist.apache.org/repos/dist/dev/incubator/pekko/1.0.0-RC1
- once this is committed to svn, you should receive an automated email from `no-reply@reporter.apache.org` with a link to `https://reporter.apache.org/addrelease.html?pekko` or something like that
    - follow that link and record the release and the date - prefix the release, eg 'Pekko 1.0.0'
    - we will have a 'Pekko HTTP 1.0.0' in due course so we need to differentiate them
- use https://repository.apache.org/ UI to release the staged 1.0.0 jars
    - drop the 1.0.0-RC1 jars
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


