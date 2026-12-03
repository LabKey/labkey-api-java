# The LabKey Remote API Library for SAS

Library of macros for use in accessing LabKey Server via SAS.

For more information on the library, including setup instructions and
examples, see our [SAS API](https://www.labkey.org/Documentation/wiki-page.view?name=sasAPI)
documentation.

This library is licensed under the [Apache 2.0 open-source license](http://www.apache.org/licenses/LICENSE-2.0).

See the [change log](CHANGELOG.md) for information on the released versions.

### Publishing

For publishing a new version of this library, follow the same pattern as outlined 
in our [internal documentation](https://internal.labkey.com/Handbook/Dev/wiki-page.view?name=mavenArtifacts)
for publishing a new version of the java API client library, skipping the
part about publishing to Maven Central.

Hints for building this branch:

* Run Gradle from this directory with JDK 17 or earlier: the Gradle 7.4.2 wrapper can't run on newer JDKs.
  The JDK only runs Gradle; nothing here is compiled.
* The distribution bundles the published `labkey-client-api` jar named by `labkeyClientApiVersion` in
  `gradle.properties`. Keep it on the 1.x line, which targets Java 8 to match the JVM bundled with older SAS releases.
* Run `./gradlew dist` first and check the zip in `dist/client-api/sas` before publishing.
* `publish` exists only when `artifactory_user` and `artifactory_password` are set, typically in `~/.gradle/gradle.properties`.
  A `-SNAPSHOT` version publishes to `libs-snapshot-local`; drop the suffix to publish a release, then bump to the next snapshot.
* `build.gradle` works around plugin dependencies that were only on JCenter. If another one goes missing, look for it in
  Artifactory's `libs-release` or a newer patch version on Maven Central.
* TeamCity's SAS API build is paused, and the Java Remote API build fails on this branch because it expects a
  `gradlew` at the repository root. Neither one publishes, so build and publish locally.
