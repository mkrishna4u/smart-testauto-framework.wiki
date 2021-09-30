**Smart Software Testing Automation Framework** is just a software application testing automation framework that provides the way to create/maintain testcases easily. It works on the concept **"Write Less Test More"**. This can be used

* to perform end to end software testing automation for web based and desktop / native, mobile (Android, iOS etc) applications.
* to perform feature testing across multiple software applications.
* This framework provides the implementation of standard UI / HTML components i.e. DataGrid, TextBox, RadioButton, ComboBox, TextArea etc. It uses different type of locators (i.e. xpath, id, name, tag, accessibilityId, cssSelector, linkText etc.) to recognize the UI control on the web based applications. If any application that has custom UI components and can not be tested using standard UI components then you can create your own custom components using this framework classes.

This framework also provides interface with the databases with a very easy way. So you can validate your software application functionality against the data based on business logic.

# Why Smart Software Testing Automation Framework ?
* The main purpose of this framework is to standardize the automation of software application testing.
Provides integrated software application testing automation solution that uses Java programming language.
Used for rapid testcases development. You can automate anything on mobile, desktop and web applications. 
Also you can perform API Testing using this.
* It can be used for End to End Testing, Regression Testing, Smoke Testing, Functional Testing, Acceptance Testing, Integration Testing etc…
* Can be used to enhance software application quality.
* Can be used to reduce manual testing effort of software application during development / maintenance phase.

# Framework Features
* Component based approach
* DOM and Image base testing automation: It provides standard component implementation i.e. DataGrid, TextBox, TextArea, ComboBox, RadioButton, Hyperlink etc....
* Custom UI Component support: You can create your custom component. Please refer wiki page for more information.
Parameter support in xpath: You can define component xpath by specifying parameter (i.e. ':param1'). This parameter value can be changed based on input parameter. This can be used to reduce code. By doing so same component can be used many places.
* Multiple application support: You can configure multiple applications and can execute testcases across applications to test particular feature.
* Multiple user profile support / application
* Multiple database profile support / application
* Multiple web browser support: It supports all web browsers (i.e. Firefox, InternetExplorer, Chrome, Safari, Edge, Opera etc.) that selenium support.
* Support for UI Page screenshots: You can take screenshot in your testcase as and when it is required.
* Custom properties support in config files i.e. AppConfig.properties, AppDriver.propertiesm ApiConfig.properties, TestConfig.properties, user profiles etc.
* Modular, flexible & scalable design
* Support facility to test REST APIs
* Support testing automation on multiple platforms: windows, linux, mac, linux, android, iOS etc.
* Support testing automation of different type of applications (on different platform): native-app, web-app

**NOTE:** If your same application runs on different platforms and its behavior is same then we do not have to change the scripts. Same scripts will work on all the platforms. Only changes may be the Page Object / Locators. You can specify multiple locators to the same element during the definition time and framework will automatically detect the element its locator based on the platform, application type and browser type. This reduces lot of code that testers write to automate testing of the application.


