# Requirements

## 1. Functional Test Plan

Create a Test plan for functional testing of the [Sample App](http://quickforms3.eecs.uottawa.ca/sample/index.html)

Make sure to include in your test plan the following items:

   * Control Version
   * Functional Test
   * Functional Mobile
   * Admin Function
   * Report Test
   * Dashboard

Use the following users and corresponding access privileges:

* **Admins - Role: Admin**  
 
  Username: admin    
  Password: admin

* **TestUser - Role: User**  
 
  Username: TestUser    
  Password: testuser

## 2. Test Performance

Once you have confirmed all items in your functional test plan have passed the test, create a Test Plan for testing performance of the the 'Sample' App. 

To complete this step, please make sure you have completed the steps below:

   1. Use BlazeMeter to generate a test plan

   2. Open your test plan in JMeter

   3. Create different Thread Groups to test various scenarios. Modify the number of users, ramp up time, and loop count to 
test max load accepted by the app.

   4. Add the following Listeners to each of the Thread Groups in order to visualize system response:

    * Aggregate Graph 
    * View Results in Table
    * View Results in Tree 

   5. Analyze your results


## Related Tutorials

### JMeter

* [Download Latest JMeter Release](http://jmeter.apache.org/download_jmeter.cgi): To Run JMeter, in the folder selected for the download, select Binaries -> apache-jmeter-3.3.zip -> bin  and run jmeter.bat (for Windows) or jmeter (for Unix) file. The GUI will appear. Use the GUI only fro creating the test Script. The GUI cannot be ised for load testing.

* [JMeter - Getting Started](http://jmeter.apache.org/usermanual/get-started.html)

* [Building a Test Plan](http://jmeter.apache.org/usermanual/build-test-plan.html)

* [Analyzing JMeter Results](https://octoperf.com/blog/2017/10/19/how-to-analyze-jmeter-results/)

### BlazeMeter

* [BlazeMeter & JMeter](https://www.blazemeter.com/jmeter)
