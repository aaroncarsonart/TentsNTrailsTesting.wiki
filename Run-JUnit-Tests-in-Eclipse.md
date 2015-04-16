This tutorial will show how to run the tests written for Sprint 6 using both Eclipse's JUnit Runner and from the command line.

#### Prerequisites
- [Setup Github project in Eclipse](https://github.com/aaroncarsonart/TentsNTrailsTesting/wiki/Importing-Eclipse-Project-from-Github "Setup Tutorial")

### Steps
1. Open the project in Eclipse, and in the Package Explorer, navigate to _com.tentsnTrails.testing_.  This package contains all the testing code.  Sprint-specific code is in the corresponding sprint packages, while the project-level test suites are in this main package.

  ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/01-OpenProject.png "select the package")

2. The Website URL that all test code points to is set in `TentsNTrails.java` on the static variable `URL`.  Verify the correct website URL is set:

   ```java
   public static final String URL =  "http://tentsntrails-test.azurewebsites.net";
   ```

3. Open `RegressionTestSuite.java`.  This is a test suite, which defines a test suite of classes to run.  The basic anatomy of a test suite class is:

   ```java
   @RunWith(Suite.class)
   @Suite.SuiteClasses({
       MyTestClass1.class,
       MyTestClass2.class,
       MyTestClass3.class
   })
   
   public class MyExampleTestSuite {}
   ```

4.  _More to come soon!_