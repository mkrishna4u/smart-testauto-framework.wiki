To use this framework first you can create Web Page Objects class. In that class you can create all the UI Components Objects like TextBoxSD, CheckBoxSD, ComboboxSD etc. These UI components/objects can be used during testscript / strp definition writing. For example:

	public interface MyAppLoginPageObjects {
	    TextBoxSD Textbox_Username = new TextBoxSD("Username")
                                   .addPlatformLocatorForNativeApp(PlatformType.windows, LocateBy.AccessibilityId, "automationId/accessibilityId")
                                   .addPlatformLocatorForWebApp(PlatformType.android_mobile, WebBrowserType.chrome, LocateBy.xpath, "xpath...");
	    TextBoxSD Textbox_Password = new TextBoxSD("Password", "xpath...");
	    ButtonSD Button_Login = new ButtonSD("Login", "xpath...");
	}

	public interface MyAppLoginSuccessPageObjects {
	    LabelSD Label_WelcomeMsg = new LabelSD ("Welcome User !", "xpath...");
	    ButtonSD Button_Logout = new ButtonSD("Logout", "xpath...");
	}

Now implement LoginPageValidator and LoginSuccessPageValidator for your application. Example:

	public class MyAppPageValidator extends LoginPageValidator {
		
		public MyAppPageValidator() {
			super(null, null);
		}

                @Override
                public void setInitParams((SmartAppDriver appDriver) {
                    this.appDriver = appDriver;
                }

		@Override
		protected void tryLogin(String activeUserProfileName) {
			AppConfig appConfig = appDriver.getAppConfig();
			UserProfile userProfile = appConfig.getUserProfile(activeUserProfileName);
			
			MyAppLoginPageObjects.Textbox_Username.getValidator(appDriver, null)
				.typeText(userProfile.getAppLoginUserId(), 15);		
			MyAppLoginPageObjects.Textbox_Password.getValidator(appDriver, null)
				.typeText(userProfile.getAppLoginUserPassword(), 0);
				
			MyAppLoginPageObjects.Button_Login.getValidator(appDriver, null).click(0);		
		}

		@Override
		protected void validateInfo(String activeUserProfileName) {
			MyAppLoginPageObjects.Textbox_Username.getValidator(appDriver, null)
				.validatePresent(15);
		}

		@Override
		public boolean checkLoginPageVisible(String activeUserProfileName) {
			return MyAppLoginPageObjects.Textbox_Username.getValidator(appDriver, null).isVisible(15);
		}
	}

	public class MyAppLoginSuccessPageValidator extends LoginSuccessPageValidator {

		public MyAppLoginSuccessPageValidator() {
			super(null, null);
		}
			
		@Override
		protected void tryLogout(String activeUserProfileName) {
			MyAppLoginSuccessPageObjects.Button_Logout.getValidator(appDriver, null).click(10);
		}

		@Override
		protected void validateInfo(String activeUserProfileName) {
			MyAppLoginSuccessPageObjects.Label_WelcomeMsg
				.getValidator(appDriver, null).validatePresent(15);		
		}

		@Override
		protected boolean checkLoginSuccessPageVisible(String activeUserProfileName) {		
			return MyAppLoginSuccessPageObjects.Label_WelcomeMsg
					.getValidator(appDriver, null).isVisible(15);
		}
	}

Configure these two classes in AppConfig.properties file for the following properties:
APP_LOGIN_PAGE_VALIDATOR_CLASS, APP_LOGIN_SUCCESS_PAGE_VALIDATOR_CLASS

Now create the test class in TestNG

	@Test
	public class LoginLogoutTest {
	    private DefaultAppConnector appConnector;
            private SmartAppDriver appDriver;

	    public LoginLogoutTest () {
	        appConnector = SmartAppConnector.connect("myAppNameAsConfiguredIn: AppConfig.properties");
                	    }

	    public void testLogin() {
	        appDriver = appConnector.setActiveUserProfileName("MyTestUserProfile: Present in test-config/apps-config/<my-app>/user-profiles/...");

	    }

            public void testLogout() {
	        appConnector.logoutAndQuit();
	    }
	}

You are done... execute your TestNG test.

To know more about how to write Cucumber Test cases and its step definition, please refer <https://github.com/mkrishna4u/smart-testauto-quickstart-java> quickstart project. It contains the full directory structure. You can download this project, modify this according to your applications and your are done.