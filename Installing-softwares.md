In this project, I am working on visual studio community, Appium, c#, Android Real devices.
* Install visual studio community 2022
* Appium Installation process
  1. Appium is open source tool to automate mobile applications.It supports multi-programming application.
  2. Download the node.js from this link [node.js](https://nodejs.org/en/download). Then open the command prompt and check node.js is installed. cmd- `node --version`, `npm --version`.
 3. Install Appium with node.js `npm install -g appium`. check the appium installed `appium --version`. Then start the appium server.
 4.Install appium desktop from the github
 5. To check appium installation & dependencies
   Install appium-doctor [https://github.com/appium/appium-doctor]
    `npm install appium-doctor -g
    appium-doctor -h
    appium-doctor --android`
* To connect real android mobile device on windows
   -Intially install the java in the desktop and the Android studio. 
   -set the environment variable in settings on Andriod studio : ANDROID_SDK_ROOT: path location in the local system and in system variable in path location paste the following lines: C:\Program Files (x86)\Android\Sdk\platform-tools, %ANDROID_SDK_ROOT%, %ANDROID_SDK_ROOT%\platform-tools, C:\Program Files (x86)\Android\Sdk.
  -set the environment variable in settings for Java : JAVA_HOME: `C:\Program Files\Java\jdk-1.8`., in path location paste : %JAVA_HOME%, %JAVA_HOME%\bin, %JAVA_HOME%\lib, C:\Program Files\Java\jdk-1.8.

* For andriod- UIAutomator 2 works as a driver/tool understand the how the communication happen. Appium server sends request to UIAutomator2 and respond back. This functionality works on the capabilities.
  For ios- XCUITest work as a driver/tool 


    

