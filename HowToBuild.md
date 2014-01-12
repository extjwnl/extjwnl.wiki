# Build

extJWNL is build using [Apache Maven](http://maven.apache.org). Download and install it. Then go to the folder with extJWNL source and execute 

```cmd
mvn install
```

This will create the artifacts and install them into the local Maven repository. You might want to skip tests if you do not have the test infrastructure configured properly:

```cmd
mvn install -Dmaven.test.skip=true
```

If you need also source and Javadoc artifacts created in your local repository, you might want to run

```cmd
mvn install -Psonatype-oss-release
```

This will create the same amount of artifacts as in Maven Central, however, you will need [GPG](http://www.gnupg.org/) installed, because this profile uses it for signing packages.

# Test infrastructure

There are two test profiles available: `tests` and `integration-tests`.

The `tests` profile enables normal unit tests and coverage. Most tests run in memory, using test resources for configuration. Some tests run on unpacked copy of WordNet 3.0 data files.

The `integration-tests` profiles enables integration test (applicable to `utilities`) module. Integration tests convert WordNet 3.1 data into map and H2 database format and run tests. The convertion is done once and converted data will be preserved till the next `mvn clean`.