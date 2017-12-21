Once the functionality of the app has been tested, the next step will be to test the app for Quality of Service (QofS). This type of test will measure load, performance, reliability, scalability and availability. There are various tools that can be used for this purpose. In this Wiki, we will provide an introduction to two tools that can be used for performance testing: JMeter and BlazeMeter.


## JMeter

Is an open source application, 100% Pure Java, designed to load test functional behaviour and measure performance (Apache Software Foundation, 2017a). 


**Performance test** is carried over to measure how different components of an app perform under specific conditions. This type of tests are designed to ensure scalability and reliability of the product or system and allows identifying any possible performance issues so they can be addressed prior to deployment of an app. Performance tests can be classified into different categories (Molyneaux, 2009). This Wiki will focus on the following two types of performance tests::


  a) **Load Test**, is the process of adding load to a system to measure and analyze system response. Load Tests measures system response under expected workload circumstances.

  b) **Stress Test**, is the process of adding load to a system above the expected maximum load in order to measure system response during peak workload conditions.


To create a performance test with JMeter, you will need to follow the steps below (Apache Software Foundation, 2017b) :

**1. Build a test plan:** JMeter lets you record a test plan or you can manually build your plan. The test plan lists the steps JMeter will execute when run. When building the test plan you will need to specify one (or many) Thread Group(s), logic controllers, sample generating controllers, listeners, timers, assertions and configuration elements. For more information on each of these elements, click [Apache JMeter - User’s Manual: Getting Started](http://jmeter.apache.org/usermanual/get-started.html). 

In this Wiki, we will focus on JMeter Threads Groups and Listeners. 

**JMeter Thread Groups** control the number of threads or users that will hit the application. For each Thread Group, you can control the following elements:


* Number of Threads: Number of users that will hit the application
* Ramp-Up Period: How long it will take JMeter to run all threads.
* Loop Count: Number of iterations for each test.

The following images show a sample of JMeter GUI.

![jmeter - add a thread](https://user-images.githubusercontent.com/11915117/34240974-0be5e646-e5e0-11e7-9e18-c96ca7339af8.png)

Figure 1: JMeter Add New Thread Group

![thread group](https://user-images.githubusercontent.com/11915117/34241408-438b8df0-e5e3-11e7-9b84-057d0ebbd3a7.png)

Figure 2: JMeter Thread Group - Detail

**Listeners** let you visualize ("listen") your JMeter test plan results in the form of tables, graphs, trees or aggregate reports.



**2. Load Test running**

**3. Load Test Analysis**




### REFERENCES
Apache Software Foundation. (2017a). Apache JMeter - Apache JMeterTM. Retrieved December 20, 2017, from [http://jmeter.apache.org/](http://jmeter.apache.org/)


Apache Software Foundation. (2017b). Apache JMeter - User’s Manual: Getting Started. Retrieved December 20, 2017, from [http://jmeter.apache.org/usermanual/get-started.html](http://jmeter.apache.org/usermanual/get-started.html)

Molyneaux, I. (2009). The art of application performance testing. O’Reilly Media, Inc. Retrieved from https://en.wikipedia.org/wiki/Software_performance_testing#Load_testing

