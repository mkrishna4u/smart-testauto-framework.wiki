To use this framework first you can create Web Page Objects class. In that class you can create all the UI Components Objects like TextBoxSD, CheckBoxSD, ComboboxSD etc. These UI components/objects can be used during testscript / strp definition writing. For example:

	public interface MyAppLoginPageObjects {
	    public static final TextBoxSD TEXTBOX_USERNAME = new TextBoxSD("Username", "xpath...");
	    public static final TextBoxSD TEXTBOX_PASSWORD = new TextBoxSD("Password", "xpath...");
	    public static final ButtonSD BUTTON_LOGIN = new ButtonSD("Login", "xpath...");
	}

	public interface MyAppLoginSuccessPageObjects {
	    public static final LabelSD LABEL_WELCOME_MSG = new LabelSD ("Welcome User !", "xpath...");
	    public static final ButtonSD BUTTON_LOGOUT = new ButtonSD("Logout", "xpath...");
	}

Now implement LoginPageValidator and LoginSuccessPageValidator for your application. Example:

	public class MyAppPageValidator extends LoginPageValidator {
		
		public MyAppPageValidator() {
			super(null, null);
		}

		@Override
		protected void tryLogin(String activeUserProfileName) {
			AppConfig appConfig = browser.getAppConfig();
			UserProfile userProfile = appConfig.getUserProfile(activeUserProfileName);
			
			MyAppLoginPageObjects.TEXTBOX_USERNAME.getValidator(browser, null)
				.typeText(userProfile.getAppLoginUserId(), 15);		
			MyAppLoginPageObjects.TEXTBOX_PASSWORD.getValidator(browser, null)
				.typeText(userProfile.getAppLoginUserPassword(), 0);
				
			MyAppLoginPageObjects.BUTTON_LOGIN.getValidator(browser, null).click(0);		
		}

		@Override
		protected void validateInfo(String activeUserProfileName) {
			MyAppLoginPageObjects.TEXTBOX_USERNAME.getValidator(browser, null)
				.validatePresent(15);
		}

		@Override
		public boolean checkLoginPageVisible(String activeUserProfileName) {
			return MyAppLoginPageObjects.TEXTBOX_USERNAME.getValidator(browser, null).isVisible(15);
		}
	}

	public class MyAppLoginSuccessPageValidator extends LoginSuccessPageValidator {

		public MyAppLoginSuccessPageValidator() {
			super(null, null);
		}
			
		@Override
		protected void tryLogout(String activeUserProfileName) {
			MyAppLoginSuccessPageObjects.BUTTON_LOGOUT.getValidator(browser, null).click(10);
		}

		@Override
		protected void validateInfo(String activeUserProfileName) {
			MyAppLoginSuccessPageObjects.LABEL_WELCOME_MSG
				.getValidator(browser, null).validatePresent(15);		
		}

		@Override
		protected boolean checkLoginSuccessPageVisible(String activeUserProfileName) {		
			return MyAppLoginSuccessPageObjects.LABEL_WELCOME_MSG
					.getValidator(browser, null).isVisible(15);
		}
	}

Configure these two classes in AppConfig.properties file.

Now create the test class in TestNG

	@Test
	public class LoginTest {
	    private DefaultUITestHelper testHelper;

	    public LoginTest() {
	        testHelper = DefaultUITestHelper.getInstance();
	    }

	    public void testLogin() {
	        testHelper.checkLogoutAndLoginAgain("UserProfileName");
	    }
	}

You are done... execute your TestNG test.

To know more about how to write Cucumber Test cases and its step definition, please refer <https://github.com/mkrishna4u/smart-testauto-quickstart-java> quickstart project. It contains the full directory structure. You can download this project, modify this according to your applications and your are done.