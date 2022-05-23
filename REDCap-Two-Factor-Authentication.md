Two-factor authentication (2FA) provides greater security with regard to users logging in to the system.

While the standard login process consists of entering a username and password, 2FA provides a second step after the initial login by entering a entering a six-digit verification code received via email.

## Logging in with 2FA

![REDCap_2FA_prompt](uploads/9419d77459d8d6b84ee7463e02e4e345/REDCap_2FA_prompt.png)

After entering your password, REDCap will prompt you to enter a code.

When initially logging in with 2FA you must choose email. REDCap will email you a six-digit code to enter.

![REDCap_2FA_enter_code](uploads/2cf38013608ce44b16d20c2623015de5/REDCap_2FA_enter_code.png)

Enter the six-digit code.

## Setting up mobile authentication 

To setup mobile authentication you must first login and authenticate via email.

When logged into REDCap click "My Profile" in the upper-right corner.

In the "Login-related options" section click "Set up authenticator two-step login" under the two password options (it names a different app, ignore and use Duo Mobile or Microsoft Authenticator).

![REDCap_2FA_duo_add](uploads/fd6bb59bfc0091e3b138852c1dd85fa0/REDCap_2FA_duo_add.jpg)

In the Duo Mobile or Microsoft Authenticator app, press the "+" sign in the upper-right corner.

Scan the QR code in the Duo Mobile or Microsoft Authenticator app.

![REDCap_2FA_duo_code](uploads/752200ba84ef42d1dfab7064787464b3/REDCap_2FA_duo_code.jpg)

Once loaded, the Duo Mobile or Microsoft Authenticator authenticator app will now generate your code upon request.

If you do not see the code, press the "v" to display.

You do not need to be connected to any network for the code once it is loaded in the app.

The code is time-limited and resets every 30 seconds.
