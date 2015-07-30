The following section describes how to build the SDK from source and how to generate projects based on the local build.

### Prerequisites
Make sure you have setup and configured Spring Loaded, Maven, JDK, etc, see [Alfresco Documentation](http://docs.alfresco.com/5.0/concepts/alfresco-sdk-installing-prerequisite-software.html). 

### For Maven specific information
Check out the generated [Maven Site](https://artifacts.alfresco.com/nexus/content/repositories/alfresco-docs/alfresco-sdk-aggregator/latest/index.html).

### Building from Source

Get the SDK source:
```
$ git clone https://github.com/Alfresco/alfresco-sdk.git
```

Step into the parent SDK project:
```
$ cd alfresco-sdk
```

Build the SDK and skip tests (skipping tests is useful for quicker builds):
```
alfresco-sdk$ mvn clean install -Dmaven.test.skip=true
```

### Run tests (by default only tests against Alfresco Community are run)
```
$ mvn clean install
```

### Run all tests (including Enterprise)
```
$ mvn clean install -Penterprise-tests
```

### Generating an extension project from the local build
```
$ mvn archetype:generate -DarchetypeCatalog=local
```

This project is released under the Apache License, Version 2.0. It's a community driven project which is supported for Alfresco Development (please refere to the official Alfresco Documentation for supported features.