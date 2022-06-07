REDCap is an electronic data capture platform we use for clinical data collection.

Most REDCap data collection projects are one of two types:

* Common lab-wide collection projects (self-reports, assessments, consents, prescreen surveys)
* PI specific projects

## Common Collection Projects

The Common Self-report Scales project contains the Oracle integrated self-report scales.

A complete list of available self-report scales can viewed on Oracle.

The Common Interview contains the CAPA, GOASSESS, and other assessed instruments

Active collection projects:
* Common Interview Scales
* Common Self-report Scales

Inactive collection projects:
* BBL CAPA Interview Combined
* BBL Self-report and State/Trait Scales
* BBL Developmental Scales (Tanner/Substance/SPQ)
* BBL Imaging Scales (STAI/STAXI/Postscan)

## [[Electronic Consents]]

Consents (design and access) are managed by clinical and BIT.

## PI Projects

PI projects are managed entirely by the PI and their coordinator(s) including design, access, and user rights.

## [[Contact Forms]]

The contact forms (design and access) are managed by BIT.

### Before Requesting a Contact Form

The contact forms are hosted on redcap.med.upenn.edu which is managed by PMACS.

You will need a PMACS account and REDCap access before requesting a form. If you do not have those accounts request in #it_issues.

### Requesting a Contact Form

Post in your study channel that you are requesting a contact form.

Include your IRB number, who will need access, and who will get notifications for submissions (all users *must* have PMACS/redcap.med accounts before requesting).

## Prescreen Surveys

The prescreen surveys (design and access) are managed by BIT.

## Alerts & Notifications

Select BIT managed projects have email Alerts & Notifications enabled.

[[REDCap Alerts & Notifications|View those projects and their details.]]

## Missing Data Codes

Select projects have project-wide missing data codes enabled. These codes can be used on all fields (unless a field is specifically marked with the @nomissing action tag).

```
* UNK, Unknown
* NA, Not applicable
* M, Missing
* UR, Unable to rate
```

## Reports and Exports

Data can be exported from either by any coordinator or PI using the Data Exports, Reports, and Stats application.

![redcap-reports](uploads/6bc7fba6a904ca322f264504c71b760d/redcap-reports.png)

REDCap provides [a training video about Data Exports, Reports, and Stats](https://redcap.vanderbilt.edu/consortium/videoplayer.php?video=exports_reports01.mp4&title=How%20to%20use%20Data%20Exports,%20Reports,%20and%20Stats&referer=axis.med.upenn.edu).

When making reports, please tag with your username in parenthesis after the report name (e.g. "My Report (pennkey)") and organize it in your PI's folder.

The codebook for every project is located at the top of the lefthand sidebar.

## Password Reset

To reset your REDCap account password click the "Forgot your password?" link next to the login button.

If you have not set your security questions you will have to request a manual reset of your password on Slack. After you have reset your account, set your security questions. Manual password resets require an admin to intervene and may not happen as quick as you need it. Automatic ones will happen instantly.

If you need to reset your password (or any other account management) for other REDCap servers such as redcap.med.upenn.edu or redcap.chop.edu you need to follow the contact instructions on their home pages.

## Account Suspension

For security reasons, all accounts automatically suspended after 180 days of inactivity (i.e. you do not log in).

Student accounts automatically suspend at the end of the current semester if not end date is specified (supervisors are notified beforehand if their access needs to be extended).

## REDCap Accounts

REDCap accounts for axis.med.upenn.edu are requested on Slack ''after BIT onboarding is complete'' by the person training the new user.

REDCap accounts for external servers must be requested by following their procedure for new accounts.

## REDCap Two-Factor Authentication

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

## REDCap Servers

The above applies exclusively to the BBL REDCap server, axis.med.upenn.edu.

### BIT server

* axis.med.upenn.edu is the primary REDCap data collection server managed by BIT

### External servers

* redcap.med.upenn.edu is a REDCap server managed by PSOM/PMACS
* redcap.chop.edu is a REDCap server managed by CHOP

### Retired servers

* banshee.uphs.upenn.edu was a BBL REDCap collection server, it was retired and data was archived to psycha1
* selkie.uphs.upenn.edu was a BBL REDCap data repository server, it was retired and data was archived to psycha1