# Credentials

* Customer SuccessDevRelExp Sonatype_service_account  - id:328 - Nextu credentials
* Customer SuccessDevRelExp GPG_JAVA_SDK_MAVEN - id:774 - GPG key

# Release process

> X.Y.Z-SNAPSHOT vs X.Y.Z

## Pipeline release

## Manual release

1. Copy the `local.properties.template` file in this directory to `local.properties` (which will be ignored by Git)).
1. Set each variable on `local.properties` from the password manager, or contact @Kentico/developer-relations team to get them.
1. Set version you want to publish in [`build.gradle`](./build.gradle#L69).
1. Build the solution `./gradlew build`.
1. Run `./gradlew bintrayUpload`.