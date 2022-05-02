Currently this framework integrates TestNG, Cucumber, Selenium, Sikulix, Hibernate, Appium.
It defines the generic structure for storing configuration files, cucumber feature files, sikuli resources, step definitions, test data and test reports. You can use the following link to setup your testing environment: 
* <https://github.com/mkrishna4u/smart-testauto-quickstart-java> : This project is a quickstart project, using that you can very easily created the whole environment within 5 minutes. You have to follow the instructions there to setup your testing automation environment.

If you are using the java based testing environment, add the following maven dependency in your project:

	<dependency>
	   <groupId>org.uitnet.testing</groupId>
	   <artifactId>smart-testauto-framework</artifactId>
	   <version>4.0.0</version>
	</dependency>

and setup the project directory structure as per the guidelines in <https://github.com/mkrishna4u/smart-testauto-quickstart-java>.

Just after that you can start writing your testcases in TestNG or Cucumber.

For more information on TestNG, please visit http://testng.org/doc/index.html <br>
For more information on Cucumber, please visit https://cucumber.io/
