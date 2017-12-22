## JMeter

Is an open source application, 100% Pure Java, designed to load test functional behaviour and measure performance (Apache Software Foundation, 2017a). 

To create a performance test with JMeter, you will need to follow the steps below (Apache Software Foundation, 2017b) :

**1. Build a test plan:** JMeter lets you record a test plan or you can manually build your plan. The test plan lists the steps JMeter will execute when run. When building the test plan you will need to specify one (or many) Thread Group(s), logic controllers, sample generating controllers, listeners, timers, assertions and configuration elements. For more information on each of these elements, click [Apache JMeter - User’s Manual: Getting Started](http://jmeter.apache.org/usermanual/get-started.html). 

**2. Load Test Running**

**3. Load Test Analysis**

In this Wiki, we will focus on the following elements of a test plan: JMeter Threads Groups and Listeners. 

## JMeter Thread Groups 

JMeter Thread Groups control the number of threads (users) that will hit the application. For each Thread Group, you can control the following elements:


* Number of Threads: Number of users that will hit the application
* Ramp-Up Period: How long it will take JMeter to run all threads.
* Loop Count: Number of iterations for each test.

The following images show examples of JMeter GUI.

**JMeter Add New Thread Group**

![jmeter - add a thread](https://user-images.githubusercontent.com/11915117/34240974-0be5e646-e5e0-11e7-9e18-c96ca7339af8.png)

**JMeter Thread Group - Detail**

![thread group](https://user-images.githubusercontent.com/11915117/34241408-438b8df0-e5e3-11e7-9b84-057d0ebbd3a7.png)



## Listeners

Listeners let you visualize ("listen") your JMeter test plan results. Some Listener visualizations types you can use in JMeter are:

 * Graphs: Used to visualize response times on a graph.
 * Results Tree: Shows details of sampler requests and responses. 
 * Tables and Summary Reports: Shows summary of sampler response.

**Listener: Results Graph Example**

![listener example](https://user-images.githubusercontent.com/11915117/34244636-3c5104be-e5f4-11e7-95ef-20e5019f6576.png)


**Listener: Results Tree Example**

![listener example - tree](https://user-images.githubusercontent.com/11915117/34259478-5fc9e820-e630-11e7-9e12-921ade8098b2.png)

**Listener: Results Summary Example**

![listener summary report example](https://user-images.githubusercontent.com/11915117/34259771-877a1966-e631-11e7-8876-16352be26c1a.png)

**JMeter Add a Listener to your Test Plan**

To add a Listener to your test plan, select the Thread Group, click on Edit -> Add -> Listener and select the Listener type, e.g. View Result Tree, Aggregate Graph, Aggregate Report, etc.

![how to add a listener](https://user-images.githubusercontent.com/11915117/34260042-78b1d81e-e632-11e7-958f-d8d208ceaa40.png)

### REFERENCES
Apache Software Foundation. (2017a). Apache JMeter - Apache JMeterTM. Retrieved December 20, 2017, from [http://jmeter.apache.org/](http://jmeter.apache.org/)


Apache Software Foundation. (2017b). Apache JMeter - User’s Manual: Getting Started. Retrieved December 20, 2017, from [http://jmeter.apache.org/usermanual/get-started.html](http://jmeter.apache.org/usermanual/get-started.html)

Molyneaux, I. (2009). The art of application performance testing. O’Reilly Media, Inc. Retrieved from https://en.wikipedia.org/wiki/Software_performance_testing#Load_testing
