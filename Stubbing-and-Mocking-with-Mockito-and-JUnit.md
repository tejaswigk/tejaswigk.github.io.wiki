Mocking and stubbing are the cornerstones of having quick and simple unit tests. Mocks are useful if you have a dependency on an external system, file reading takes too long, the database connection is unreliable, or if you don’t want to send an email after every test.

Unlike with integration or functional tests, where the real system is being tested as a whole, unit tests should focus on a single class. Everything else should be either a simple class or a mock. [Mockito](http://site.mockito.org/) now seems to be the dominant Mocking framework in Java, and is now in its second version. [Spock](http://spockframework.org/) is also a great solution that we will explore in a future article.

We will cover:

Downloading and setting up of Mockito — the most popular Java framework for mocking/stubbing,
Some brief theory on when and why you want to use Mockito,
Stubbing return data from methods,
Verifying interactions,
Using argument captors, and
Returning custom mocked responses.
Despite the version number, Mockito is mostly the same as Mockito 1, as far as the external API is concerned. If you have any existing Mockito tests, you may need to change some imports. However, other than that, upgrading to Mockito should be easy regardless of your code size.

# **Prerequisites**
It is assumed that you already have a Java project and you want to write unit tests for it. We will need:

A sample Java project constructed in a well-disciplined manner, i.e. using Dependency Injection,
A valid pom.xml file that builds the project,
Maven installed—the command mvn should be available in your command line, and
Internet access to download Maven dependencies.
Mockito is commonly used with JUnit. Therefore, familiarity with JUnit is essential. It is also assumed that we already know our way around basic Maven builds. If not, then feel free to consult its official documentation first.

# **Setting Up Mockito**
Mockito is already distributed via Maven central, so using it in a Java forward is a painless process. We need to modify the pom.xml:

    <dependencies>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.12</version>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.mockito</groupId>
			<artifactId>mockito-core</artifactId>
			<version>3.2.4</version>
			<scope>test</scope>
		</dependency>
   </dependencies>
Mockito offers two equivalent ways of mocking:

* Using static methods and
* Using @Mock annotations.
All the examples in this article use static methods. Feel free to use annotations instead, but make sure that you agree on a single solution with the rest of your team, so that unit tests are written in a common format.

# **Quick Crash Course on Mocking and Stubbing**
The theory behind mocking and stubbing is so vast that it would need an entire book on its own. This tutorial will summarize the basics of it.

Tutorials for mocking in other languages if your interests go beyond Java:

* Mocking in Python
* Mocking in Ruby
* Mocking in Javascript

# **The Position of Unit Tests in the Testing Pyramid**
Even after all these years, we still don’t have common terminology for unit tests. Just to make things clear, we’ll define unit tests as the tests that sit at the bottom of the [testing pyramid](https://martinfowler.com/bliki/TestPyramid.html).

These tests:

* examine a single class,
* require just the source code of the application, instead of a running instance,
* are fast,
* are not affected by external systems, e.g. web services or databases, and
* perform little or no I/O, e.g. no real database connections.

These tests are the mainstay of your whole test suite and should comprise the bulk number of all your tests. In this article, we talk about these tests exclusively. Some developers confuse unit tests with the second layer of the testing pyramid which is called integration tests, or service tests, or system tests, or functional tests.

This distinction is important. A test that writes to a database or reads JSON from a web service is NOT a unit test. It can become a unit test if you mock that external web service. Unit tests and integration tests should also be handled differently Reference: [tutorial](https://semaphoreci.com/community/tutorials/how-to-split-junit-tests-in-a-continuous-integration-environment).



Reference: https://semaphoreci.com/community/tutorials/stubbing-and-mocking-with-mockito-2-and-junit