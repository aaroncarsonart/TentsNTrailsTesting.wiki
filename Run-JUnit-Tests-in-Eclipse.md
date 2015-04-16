This tutorial will show how to run the tests written for Sprint 6 using both the _Eclipse JUnit Launcher_ and from the command line using a `main` method..

#### Prerequisites
- [Setup Github project in Eclipse](https://github.com/aaroncarsonart/TentsNTrailsTesting/wiki/Importing-Eclipse-Project-from-Github "Setup Tutorial")

### Using the _Eclipse JUnit Launcher_
1. ##### Open Project
   Open the project in Eclipse, and in the Package Explorer, navigate to _com.tentsnTrails.testing_.  This package contains all the testing code.  Sprint-specific code is in the corresponding sprint packages, while the project-level test suites are in this main package.

  ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/01-OpenProject.png "select the package")



2. ##### Set Website URL
   When you export a Selenium test case to JUnit java source code, it hard-codes the Website URL into the file.  I abstracted the Website URL for each test of Sprint 6 to point to variable `TentsNTrails.URL`, so we only have to change teh URL once to run all tests on a newly published website.  Open `TentsNTrails.java` and verify the correct, current website URL is set:

   ```java
   public static final String URL =  "http://tentsntrails-test.azurewebsites.net";
   ```

3. ##### Run a Single JUnit Test
   To run a single JUnit test class, open `sprint5.MergeLocations.java`, and press the green _Run_ button in the Eclipse toolbar.  
   ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/07-RunFromToolbar.png "run as JUnit test")

   You may need to specify to run using _Eclipse's JUnit Launcher_ before the test will run.  
   ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/08-EclipseJUnitLauncher.png "run as JUnit test")

   Alternatively, you can run the class as a JUnit Test by selecting the menu option _Run >> Run As >> JUnit Test_.

   ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/09-RunAsJUnitTest.png "run as JUnit test")

   After starting the test, the _JUnit_ window will open, and the test will run.  Firefox will start up and run through the test, then the browser will close when the test is finished.  The results are displayed in the _JUnit_ window.  The tests will show in green if ran successfully, or in red or blue if they failed or had an error.

   ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/10-JUnitTestResults.png "test results").


5. ##### Test Suites
   You can run more than one JUnit test class with test suites.  Test suites allow you to run multiple test classes in a sequential order.  The basic anatomy of a test suite class is:

   ```java

   // required annotations
   @RunWith(Suite.class)
   @Suite.SuiteClasses({

       // list your test classes here, in order you want them to run.
       MyTestClass1.class,
       MyTestClass2.class,
       MyTestClass3.class
   })
   
   // declare the class, but leave the definition empty
   public class MyExampleTestSuite {}

   ```
   
   Any java class can be listed in the annotation `@Suite.SuiteClasses({});`, but only methods with the annotations `@Before`, `@Test`, and `@After` will be invoked.  You should list any JUnit test classes exported from Selenium, or any custom test classes you write, here.  In the above example, `MyTestClass1.class` will be ran first, followed by `MyTestClass2.class`, because of how I entered them.  You can have test cases run multiple times, if you list them more than once.  The actual class itself requires no definition.

   To run a test suite, open `RegressionTestSuite.java`.  This contains all test classes written for sprints 5 and 6.  Run as shown in [Step 3](https://github.com/aaroncarsonart/TentsNTrailsTesting/wiki/Run-JUnit-Tests-in-Eclipse/_edit#run-a-single-junit-test "goto Step 3"), and each test will run, opening and closing Firefox in between the tests, and the progress will be displayed in the _JUnit_ window. 

   ![](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/Images/11-JUnitTestSuiteProgress.png "Test Suite Progress")


### Run JUnit tests using a _main()_ method

1. To run the test cases explicitly from code, write a class with a main method instantiating a new instance of `JUnitCore` and pass it the TestSuite class you want to run.  See this example code:

   ```java
   import org.junit.runner.Computer;
   import org.junit.runner.JUnitCore;

   public class JUnitFromCommandLineExample {
	
       public static void main(String[] args){

           // needed instances to run the tests
           Computer computer = new Computer();
           JUnitCore jUnitCore = new JUnitCore();

           // listener prints output to the console
           jUnitCore.addListener(new TextListener(System.out));

           // run a test (can be a test class, or a test suite)
           jUnitCore.run(computer, RegressionTestSuite.class);
       }
   }
   
   ```

   To see and run an example of this code, open [`JUnitFromCommandLineExample.java`](https://github.com/aaroncarsonart/TentsNTrailsTesting/blob/master/TentsNTrailsTesting/src/com/tentsntrails/testing/JUnitFromCommandLineExample.java "source code") from the project file and run the code using the `Run` toolbar button.

   This code can run from the command line, but I am unsure of the needed arguments to reference the files in Eclipse's package structure.