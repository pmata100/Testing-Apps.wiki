Once the functionality of the app has been tested, the next step will be to test the app for Quality of Service (QofS). This type of test will measure load, performance, reliability, scalability and availability. There are various tools that can be used for this purpose. In this Wiki, we will provide an introduction to two tools that can be used for performance testing: JMeter and BlazeMeter.


## JMeter: 

Is an open source application, 100% Pure Java, designed to load test functional behaviour and measure performance (Apache Software Foundation, 2017a). 


**Performance test** is carried over to measure how different components of an app perform under specific conditions. This type of tests are designed to ensure scalability and reliability of the product or system and allows identifying any possible performance issues so they can be addressed prior to deployment of an app. Performance tests can be classified into different categories . This Wiki will focus on the following two types of performance tests:


  a) **Load Test**, is the process of adding load to a system to measure and analyze response of the system. Load Tests measures system response under expected workload circumstances.


  b) **Stress Test**, is the process of adding load to a system above the expected maximum load in order to measure response of the systems during peak workload conditions.


JMeter can be used to conduct performance tests. You will need to follow the steps below to conduct a Load test with JMeter (Apache Software Foundation, 2017b) :


  1. Build a test plan; JMeter lets you record a test plan or you can manually build your plan. The test plan lists the steps JMeter will execute when run. When building the test plan you will need to specify one (or many) Thread Group, logic controllers, sample generating controllers, listeners, timers, assertions and configuration elements. For more information on each of these elements, click see Apache JMeter – Getting Started (Apache Software Foundation, 2017b). 
JMeter Threads Groups control the number of threads or users that will hit the application. For each thread Group, you can control the following elements:


   a. Number of Threads: Number of users that will hit the application

   b. Ramp-Up Period: How long it will take JMeter to run all threads.

   c. Loop Count: Number of iterations for each test.

The images below show a sample of JMeter GUI.

![jmeter - add a thread](https://user-images.githubusercontent.com/11915117/34240974-0be5e646-e5e0-11e7-9e18-c96ca7339af8.png)

Figure 2: “: JMeter: Add a Thread Group




### TUTORIALS

**JMeter**

* [Building a Test Plan](http://jmeter.apache.org/usermanual/build-test-plan.html)

* [Download Latest JMeter Release](http://jmeter.apache.org/download_jmeter.cgi): To Run JMeter, in the folder selected for the download, select Binaries -> apache-jmeter-3.3.zip -> bin  and run jmeter.bat (for Windows) or jmeter (for Unix) file. The GUI will appear. Use the GUI only fro creating the test Script. The GUI cannot be ised for load testing.

### REFERENCES
Apache Software Foundation. (2017a). Apache JMeter - Apache JMeterTM. Retrieved December 20, 2017, from [http://jmeter.apache.org/](http://jmeter.apache.org/)


Apache Software Foundation. (2017b). Apache JMeter - User’s Manual: Getting Started. Retrieved December 20, 2017, from [http://jmeter.apache.org/usermanual/get-started.html](http://jmeter.apache.org/usermanual/get-started.html)

