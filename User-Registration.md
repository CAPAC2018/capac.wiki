### This will be the first screen that the user will see, **so we'll need to make sure it looks perfect**, and it will allow them to register to our application's database and become a user.
The registration will be available using different services:
* Google Login
* Facebook Login
* Email Login - _for the email log in the user will also be requested to create a password and we will verify the address_
* Twitter Login

How will it work:
* The first time the application has opened the user will be prompted with this view in which he is requested to provide a valid registration method.
* After the user has been registered the app will continue with its normal flow (maybe a nice "Welcome *user_name*" screen).
* After this screen is closed it will be marked as not to be shown again unless the user logs out (using SharedPreferences or Flags maybe).
