### Fixed a build ordering issue when the `HDF5_ENABLE_MAVEN_DEPLOY` option is enabled

   With the `HDF5_ENABLE_MAVEN_DEPLOY` option enabled, the Java test programs under
   `java/src-jni/test` previously had an incorrect dependency tree that could result
   in build failures. The test programs would get built before the platform-specific
   JAR file created for Maven was copied to the more generic "jarhdf5-<version>.jar"
   name which the test programs depended on. Building of those test programs is now
   deferred until the copying step has completed.

   Fixes GitHub issue #6748
