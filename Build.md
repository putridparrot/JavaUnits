# Build

mvn verify

# Deploy to Maven Central

Increase the version in pom.xml and README.md and merge to main

Create a release with the version as the tag, for example 1.0.15. The Publish workflow then signs the package and publishes it to Maven Central.

It uses these repository secrets:

* CENTRAL_USERNAME and CENTRAL_PASSWORD, a user token from https://central.sonatype.com/usertoken
* GPG_PRIVATE_KEY and GPG_PASSPHRASE, the signing key
