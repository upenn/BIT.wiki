Two-factor authentication (2FA) provides greater security with regard to users logging in to the system.

While the standard login process consists of entering a username and password, 2FA provides a second step after the initial login by entering a entering a six-digit verification code received via email.

### Logging in with 2FA

<img width="600" alt="REDCap_2FA_prompt" src="https://user-images.githubusercontent.com/51673125/169879456-011e23e4-f011-4ad9-9d22-51e61f9a58d0.png">

After entering your password, REDCap will prompt you to enter a code.

When initially logging in with 2FA you must choose email. REDCap will email you a six-digit code to enter.

<img width="600" alt="REDCap_2FA_enter_code" src="https://user-images.githubusercontent.com/51673125/169879568-06a1190f-ebde-442d-9028-2807a3643756.png">

Enter the six-digit code.

### Setting up mobile authentication 

To setup mobile authentication you must first login and authenticate via email.

When logged into REDCap click "My Profile" in the upper-right corner.

In the "Login-related options" section click "Set up authenticator two-step login" under the two password options (it names a different app, ignore and use Duo Mobile or Microsoft Authenticator).

<img width="350" alt="REDCap_2FA_duo_add" src="https://user-images.githubusercontent.com/51673125/169879722-49256fe9-5bcf-49bf-a7aa-d973ca5ca0d4.jpg">

In the Duo Mobile or Microsoft Authenticator app, press the "+" sign in the upper-right corner.

Scan the QR code in the Duo Mobile or Microsoft Authenticator app.

<img width="350" alt="REDCap_2FA_duo_code" src="https://user-images.githubusercontent.com/51673125/169879789-9cf94da0-2351-4d84-b9b1-e0f607477ca7.jpg">

Once loaded, the Duo Mobile or Microsoft Authenticator authenticator app will now generate your code upon request.

If you do not see the code, press the "v" to display.

You do not need to be connected to any network for the code once it is loaded in the app.

The code is time-limited and resets every 30 seconds.

If you used iCloud Keychain on your Mac you can use that to generate the code.

<img width="450" alt="REDCap_2FA_iCloud_keychain_add" src="https://user-images.githubusercontent.com/51673125/212350494-1cfe6dfa-87d4-48ef-ab98-65f83f9c1c5b.png">

On the "Set up authenticator two-step login" screen right-click on the QR code and select "Set Up Verification Code".
