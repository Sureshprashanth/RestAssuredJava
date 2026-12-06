# REST Assured Java BDD

A Java REST API testing example that connects Cucumber feature files to REST Assured assertions and executes them with JUnit and Maven.

## Quick start

Use Maven and start with JDK 8 for this legacy dependency stack. Check the endpoint in the step definitions before running the suite.

```sh
git clone https://github.com/Sureshprashanth/RestAssuredJava.git
cd RestAssuredJava
mvn test
```

Maven Surefire is configured to run `CukeRunner.java`. The POM uses the legacy `com.jayway.restassured` and `info.cukes` packages.

## Explore the code

- [Feature files](src/test/resources/Features) capture API scenarios in Gherkin.
- [Java test sources](src/test/java) contain the runner and step definitions.
- [Maven configuration](pom.xml) declares JUnit 4, Cucumber 1.x, REST Assured 2.x, and JSON schema validation.
