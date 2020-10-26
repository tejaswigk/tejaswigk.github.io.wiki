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

# **The Need for Mocks and Stubs**
Mocking is the act of removing external dependencies from a unit test in order to create a controlled environment around it. Typically, we mock all other classes that interact with the class that we want to test. Common targets for mocking are:

* Database connections,
* Web services,
* Classes that are slow,
* Classes with side effects, and
* Classes with non-deterministic behavior.

For example, think of a Java class that communicates with an external payment provider, e.g. Paypal. There is no need to actually connect to the payment provider each time the unit test runs. It would be dangerous to test code that charges credit cards using a live payment environment. It would also make the unit test non-deterministic, e.g. if the payment provider is down for some reason.

Mocks and stubs are fake Java classes that replace these external dependencies. These fake classes are then instructed before the test starts to behave as you expect. More specifically:

* A stub is a fake class that comes with preprogrammed return values. It’s injected into the class under test to give you absolute control over what’s being tested as input. A typical stub is a database connection that allows you to mimic any scenario without having a real database.
* A mock is a fake class that can be examined after the test is finished for its interactions with the class under test. For example, you can ask it whether a method was called or how many times it was called. Typical mocks are classes with side effects that need to be examined, e.g. a class that sends emails or sends data to another external service.
Notice that, even though stubbing and mocking are two different things, Mockito uses “mocks” for everything so we will follow the same terminology in the sample source code.

# **Basic Stubbing with Mockito**
In our example application, we have a class that reads a customer from the database and forms their full name.

Here is the code for the customer:

    @Entity
	public class Customer {

		@Id
		@GeneratedValue(strategy = GenerationType.AUTO)
		private long id;

		private String firstName;
	
		private String lastName;
	
		//...getters and setters redacted for brevity...

	}
and here is our business class:

	public class CustomerReader {
	
		@PersistenceContext
		private EntityManager entityManager;
	
		public String findFullName(Long customerID){
			Customer customer = entityManager.find(Customer.class, customerID);
			return customer.getFirstName() +" "+customer.getLastName();
		}

	}
This class reads customers from the database via the EntityManager. So, how do we test this class?

A naive solution would be to pre-fill a real database with customers and run this test against it. This is problematic for a lot of reasons. It creates a hard dependency on a running database, and also requires an extra step to create the test data. For this example, you could make it work, but in a real-world application, this would not be practical at all.

A better solution would be to use an in-memory database. This would solve the speed problem, but it would suffer from the extra step of pre-filling the database with custom test data. Again, in a real-world application, this can get quickly out of hand, especially when multiple tests also change the initial state of the database.

The best solution for a true unit test is to completely remove the database dependency. We will stub the database connection instead, and “fool” our class to think that it is talking to a real EntityManager, while in reality, the EntityManager is a Mockito stub. This way, we have complete control over what is returned by the database connection without having to deal with an actual database.

Here is the respective unit test:

	public class CustomerReaderTest {

		@Test
		public void happyPathScenario(){
			Customer sampleCustomer = new Customer();
			sampleCustomer.setFirstName("Susan");
			sampleCustomer.setLastName("Ivanova");
		
			EntityManager entityManager = mock(EntityManager.class);
			when(entityManager.find(Customer.class,1L)).thenReturn(sampleCustomer);
		
			CustomerReader customerReader = new CustomerReader();
			customerReader.setEntityManager(entityManager);
		
			String fullName = customerReader.findFullName(1L);
			assertEquals("Susan Ivanova",fullName);
		}
	}
First, we create a sample customer. We use the real class as this is very simple and fast, a POJO actually, so no need to mock it.

Then, we mock the Entity Manager. This happens with the mock() static call. Using an annotation would also work.

The most important line of the whole test is the next one. This defines what will happen when somebody calls the find() method of the entityManager. We set it up so that our sample customer is returned, i.e. if 1 is passed as a database ID.

Finally, we create our class under test CustomerReader and pass it our own mocked Entity Manager as a dependency. For this particular example, we have added a new setter method to follow setter injection, but this would work with constructor injection as well.

From that point on, our class under test does not really know that the Entity Manager is fake. It will just call its method and get the sample Customer unaware that Mockito is behind everything.

This test satisfies all requirements outlined in the previous section. It has no external dependencies, it only needs the Java source code, it is very fast and it is completely deterministic. We did not need a database at all.




Reference: https://semaphoreci.com/community/tutorials/stubbing-and-mocking-with-mockito-2-and-junit