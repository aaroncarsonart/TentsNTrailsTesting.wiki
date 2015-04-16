This tutorial will show how to run the tests written for Sprint 6 using both Eclipse's JUnit Runner and from the command line.

#### Prerequisites
- [Setup Github project in Eclipse](https://github.com/aaroncarsonart/TentsNTrailsTesting/wiki/Importing-Eclipse-Project-from-Github "Setup Tutorial")



### Steps
1. Open the project in Eclipse, and in the Package Explorer, navigate to _com.tentsnTrails.testing_.  This package contains all the testing code.  Sprint-specific code is in the corresponding sprint packages, while the project-level test suites are in this main package.

  ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/01-OpenProject.png "select the package")



2. When you export a Selenium test case to JUnit java source code, it hard-codes the Website URL into the file.  I abstracted the Website URL for each test of Sprint 6 to point to variable `TentsNTrails.URL`, so we only have to change teh URL once to run all tests on a newly published website.  Open `TentsNTrails.java` and verify the correct, current website URL is set:

   ```java
   public static final String URL =  "http://tentsntrails-test.azurewebsites.net";
   ```



4. To run a single JUnit test class, open `sprint5.MergeLocations.java`, and press the green _Run_ button in the Eclipse toolbar.  

   ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/07-RunFromToolbar.png "run as JUnit test")

   You may need to specify to run using Eclipse's JUnit Runner before the test will run.  

   ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/08-EclipseJUnitLauncher.png "run as JUnit test")

   Alternatively, you can run the class as a JUnit Test by selecting the menu option _Run >> Run As >> JUnit Test_.

   ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/08-RunAsJUnitTest.png "run as JUnit test")



5. Open `RegressionTestSuite.java`.  This is a test suite, which defines a test suite of classes to run.  The basic anatomy of a test suite class is:

   ```java
   @RunWith(Suite.class)
   @Suite.SuiteClasses({
       MyTestClass1.class,
       MyTestClass2.class,
       MyTestClass3.class
   })
   
   public class MyExampleTestSuite {}
   ```
   
   Any java class can be listed in the annotation `@Suite.SuiteClasses({});`, but only methods with the annotations `@Before`, `@Test`, and `@After` will be invoked.  So, you should list any JUnit test classes exported from Selenium here in th


4.  _More to come soon!_