## FUNCTIONAL TEST PLAN

### Step 1  
  
Create a test plan - Version Control, which includes the following elements:    
* Date
* Version
* Description
* Responsible

### Step 2

Create the following test plans for: 1) Control Version 2) Functional  3) Functional Mobile

Use the following templates to create your test plan:

* VERSION CONTROL TEMPLATE

![version control template](https://user-images.githubusercontent.com/11915117/34310950-5893d9be-e728-11e7-9ef9-e82adafac01a.png)

* FUNCTIONAL TEST TEMPLATE


![functional testing template](https://user-images.githubusercontent.com/11915117/34311009-ab37453e-e728-11e7-98d3-684c2bccfbe6.png)

**_Note:_** Make sure to include both user types (Admins and Users) in your test cases.

## PERFORMANCE TEST

### Step 1

Create a 'Load Test' plan in BlazeMeter for Login Screen

  1. Sign in to BlazeMeter
  2. Give your 'Load Test' plan a Name
  3. Start recording your load test plan
  4. Once you have finished recording - Click on Stop
  5. Export the file to JMeter by clicking on .jmx

![export jmx](https://user-images.githubusercontent.com/11915117/34277235-e1111b00-e672-11e7-9392-c539abfda365.png)

### Step 2

Open the exported .jmx file in JMeter

![open jmx in jmeter](https://user-images.githubusercontent.com/11915117/34277412-933c371a-e673-11e7-8f1e-1b2ae29d0b64.png)

Make sure the first Thread Group is created, as shown in the image below:

![thread group - sample app](https://user-images.githubusercontent.com/11915117/34277499-02f52fda-e674-11e7-830a-7e1ffa1bc68a.png)

### Step 3

Duplicate the Thread Group to add different test scenarios. See image below.

![duplicate thread group](https://user-images.githubusercontent.com/11915117/34278212-79f1ee4a-e677-11e7-8b60-935527a96446.png)

Modify number of users, ramp up time and loop count. See image below.

![modify thread group](https://user-images.githubusercontent.com/11915117/34278320-03680434-e678-11e7-9a29-126440c69f11.png)

### Step 4

Add different Listener types to visualize test results. See image below.

![add listener - graph results](https://user-images.githubusercontent.com/11915117/34278420-a63266fa-e678-11e7-985b-de4888513f1c.png)

Use the **'View Tree' Listener** to debug the script before adding more users to the test group. Also, the 'View Tree' listener is useful to define a baseline before scaling up.

![listener view tree](https://user-images.githubusercontent.com/11915117/34279714-8a4c5a1a-e680-11e7-871d-a77ca947379e.png)

Use **Graph Results** to analyze load and performance of different test scenarios

![listener - graph results](https://user-images.githubusercontent.com/11915117/34310800-8f74d682-e727-11e7-84a5-b9369b87565c.png)

### Step 5

Run different tests and document your results.

### RELATED TUTORIALS


* [Analyzing JMeter Results](https://octoperf.com/blog/2017/10/19/how-to-analyze-jmeter-results/)







