This is early stages drafting a proposal for releasing Pekko.

The release is managed by a Release Manager (a human) and involves building and deploying artifacts (including generating SHA digests and PGP signatures for them). Emails must be sent to Apache mailing lists and a vote arranged. In fact 2 votes, one among the Pekko community and if that passes, we must organise a vote among the Apache Incubator community.

Only after passing the 2 votes can the release be finalised. This involves moving the release artifacts to official Apache release repo (from the staging repo). We also need to release the Maven artifacts. The Pekko web site must be updated to include links to download the release. Emails are also sent out announcing the release.

# Agree to start the Release Process

- Pekko dev mailing list

# Build the Source Release (Candidate)

- Grab build steps from https://github.com/pjfanning/incubator-pekko
- git tag - eg `v1.0.0-RC1`
- `sbt sourceDistGenerate`
- document the location where the artifacts are built to
- specify gpg commands need to sign them
- ensure your key is added to https://github.com/apache/incubator-pekko/blob/main/KEYS
- add the files to svn - https://dist.apache.org/repos/dist/dev/incubator/pekko

# Deploy the jars to Apache Maven Repository (staging)
- we are not yet releasing, we are just staging the jars for later release
- sbt commands here

# Organise Pekko review and vote
- basically an email to Pekko dev list
- should formalise the content of the email
- includes git tag and git commit id
- links to the source dist
- general instructions on what to verify in the source dist
- details about the Maven staged jars and how to construct a resolver for sbt (maybe also mvn)
- basic details about the voting process and the date/time of when the vote ends

# If Pekko Vote Fails
- delete the RC files in https://dist.apache.org/repos/dist/dev/incubator/pekko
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
- if we have 'RC' in the file names, remove the RC bit - also do this within the SHA digest files
- once this is committed to svn, you should receive an automated email (details to follow)
- use https://repository.apache.org/ UI to release the staged jars
- update the download page in https://github.com/pjfanning/incubator-pekko-site and deploy the updated pages
- send emails to Pekko users and dev lists
- also to Incubator general list
- also to Apache Announce list - this list is curated and don't be surprised if they bounce it back to you requesting fixes

