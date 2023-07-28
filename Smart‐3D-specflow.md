  # Performing Specflow project on Smart-3D

 ## AUTOMATION ON REAL DEVICES

    • For connecting real devices, Initially open the phone, goto settings-open a developer option orelse go to about phone-software information-press repeatedly 4 times on build-it enables the developer option, then on the developer option and enable the usb debugging.
    • Now open the UI automator on C:\Users\I-Ray\AppData\Local\Android\Sdk\tools\bin\uiautomatorviewer.
    • Now open the particular app and then open the app and take screenshot on uiautomatar.
    • Now open appium server and connect with the server.
    • Open the visual studio-execute the code and perform the actions.
    * To see the devices connect, in cmd type `adb devices`.


* Initially open the visual studio, goto extension-manage extension, download the specflow.
* Again open the specflow project with nunit. Now open the solution and right click-open th nuGet packages, then download the selenium driver,nunit,specflow.Nunit.

### Working on the Smart3D app Specflow
    • open the visual studio, select the speckflow and create with nunit project.
    • Save the project as Smart-3D
    • In feature file,goto add and open the new item, then select the feature file for specflow. In that write the name of the feature. Scenario of the content and write the given conditions. 

    • For creating hooks, create folder and name it as hooks. In side a folder create a class called new item and select specFlow and specify the specFlow hooks and specify the class name as Hooks.cs. Now open the hooks class for launching the browser and closing the browser. 
    • In hooks we learn, how to maintain and manage driver from the hooks. Basically, it will reduce the duplicate code and it saves the execution time.
    • RegisterInstanceAs- store the driver
    • Resolve- get the driver.
    • After implementing the hooks for launching and closing the driver. We have to write to a logic, how we can get a particular driver object in our step definition class.
    • In step definition, we have to define the constructor, which will accept the driver object.

### Extent Reports
In next step, we learn particular contents

    • How to install Extent Reports in specflow Selenium c#.
    • create TestResults folder.
    • Create extent Report utility class.
    • How to implement hooks in specflow selenium c#
    • Run the feature file & verify the extent report.html report.

### For creating the Extent Reports
    • Go to manage NuGet packages and install the ExtentRreport
    • _extentReports.Flush();    ---- creating logs in the html report
    • For creating reports go to project floder in file location local disk-create a floder with the name test results
    • create a utility class, before this create a one floder in visual studio called utility. Inside utility, I am creating a class called ExtentReport
    • After creating a extent report class, go to hooks
    • _feature = _extentReports.CreateTest<Feature>(featureContext.FeatureInfo.Title);
        In this we are using the ExtentReport object and calling method called createTest and providing the gerkhin keyword called feature, this will return the tilte of the feature file, once we got the title of the feature file then we are going to create a log in the extent report by using the create test and then assigning to the feature.

### SpecFlow Framework Report Generation

  * Enter this in cmd prompt `dotnet tool install --global SpecFlow.Plus.LivingDoc.CLI`
  * next enter the cmd `cd C:\Users\I-Ray\source\repos\Smart3D\Smart3D\bin\Debug\net6.0`
  * next line `livingdoc test-assembly Smart3D.dll -t TestExecution.json`
  * After this open the file explorer and goto last modifies, the it shows the livind doc and open the file, it opens the report generation.
  * For second scenario- run the second scenario, In the cmd prompt type the same cmd
        `livingdoc test-assembly Smart3D.dll -t TestExecution.json`   --- It will display the second report generation.




### Appium inspector
    • Open cmd and type appium
    • Now open the appium inspector. In appium server, give
          Remote Host:- 127.0.0.1
          Remote Port- 4723
          Remote path- wd/hub
    • Now give the particular desired capabilities
          platformName- Android
    • After completing the desired capabilities, start the session
    • It will display the Home screen of Andriod.

### Page Object Model – specflow
    • Page object model is a design pattern to create an object repository for web page elements.
    • For every web page there will be a corresponding page class.
    • Page class contains all the web page elements of that page & also it contains page methods which perform operations on those web elements.
Advantages & Disadvantages
    • Code will be more cleaner & easy to understand
    • object repository is independent of test scripts
    • Test scripts will be optimized because of elements respective abstraction methods in page class.
      Disadvantages
    • Time & Effort
    •  Specific to project


