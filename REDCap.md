REDCap is an electronic data capture platform we use for clinical data collection.

Most REDCap data collection projects are one of two types:

* Common lab-wide collection projects (self-reports, assessments, consents, prescreen surveys)
* PI specific projects

## Common Collection Projects

The Common Self-report Scales project contains the Oracle integrated self-report scales.

A complete list of available self-report scales can viewed on Oracle.

The Common Interview contains the CAPA, GOASSESS, and other assessed instruments.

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

## Prescreen Surveys

The prescreen surveys (design and access) are managed by BIT.

## Alerts & Notifications

Select BIT managed projects have email Alerts & Notifications enabled.

[[REDCap Alerts and Notifications]]

## Standard and Missing Data Codes

For clinical scales (assessments and self-reports) standard codes are used:

```
UNK, I don't know
PNS, I prefer not to say
NA, Not applicable
oth, Other
```

### Missing Data Codes

Select projects have project-wide missing data codes enabled. These codes can be used on all fields on a data entry form (unless a field is specifically marked with the @nomissing action tag).

```
UNK, Unknown
NA, Not applicable
M, Missing
UR, Unable to rate
```

## Reports and Exports

<img width="600" alt="redcap-reports" src="https://user-images.githubusercontent.com/51673125/172438277-4c7def09-a7ac-4e14-8901-a0e70b3fa233.png">

Data can be exported from either by any coordinator or PI using the Data Exports, Reports, and Stats application.

REDCap provides [a training video about Data Exports, Reports, and Stats](https://redcap.vanderbilt.edu/consortium/videoplayer.php?video=exports_reports01.mp4&title=How%20to%20use%20Data%20Exports,%20Reports,%20and%20Stats&referer=axis.med.upenn.edu).

When making reports, please tag with your username in parenthesis after the report name (e.g. "My Report (pennkey)") and organize it in your PI's folder.

The codebook for every project is located at the top of the lefthand sidebar.

## Password Reset

To reset your REDCap account password click the "Forgot your password?" link next to the login button.

If you have not set your security questions you will have to request a manual reset of your password on Slack. After you have reset your account, set your security questions. Manual password resets require an admin to intervene and may not happen as quick as you need it. Automatic ones will happen instantly.

If you need to reset your password (or any other account management) for other REDCap servers such as redcap.med.upenn.edu or redcap.chop.edu you need to follow the contact instructions on their home pages.

## Account Suspension

For security reasons, all accounts automatically suspended after 90 days of inactivity (i.e. you do not log in).

If your account is suspended you will need to request reactivation on Slack.

Student accounts automatically suspend at the end of the current semester if not end date is specified (supervisors are notified beforehand if their access needs to be extended).

## REDCap Accounts

REDCap accounts for axis.med.upenn.edu are requested on Slack ''after BIT onboarding is complete'' by the person training the new user.

All new users must complete the _[REDCap: Best Practices for Maintaining HIPAA Compliance and Protecting Personal Health Information (PHI)](https://performancemanager4.successfactors.com/saml2/Login?company=71508P&RelayState=/sf/learning?destUrl=https%253a%252f%252fupenn%252eplateau%252ecom%252flearning%252fuser%252fdeeplink%255fredirect%252ejsp%253flinkId%253dONLINE%255fCONTENT%255fSTRUCTURE%2526componentID%253dUP%252e40009%252eITEM%252eREDCAPPHI%2526componentTypeID%253dDOC%2526revisionDate%253d1643722320000%2526fromSF%253dY&company=71508P&_s.crb=wDEu2aCJIIn3VVLPAIkwUpHhv1bLUVLQQxxeE5pybz8%253d)_ training on Workday (or KnowledgeLink if applicable) and submit their certificate of completion PDF.

REDCap accounts for external servers must be requested by following their procedure for new accounts.

## [[REDCap Two-Factor Authentication]]

For security, we require two-factor authentication (2FA) to access our REDCap server. Instructions on [managing REDCap 2FA are here](REDCap Two-Factor Authentication).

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

## Further Reading

### PHI and REDCap

* [A beginner’s guide to avoiding Protected Health Information (PHI) issues in clinical research – With how-to’s in REDCap Data Management Software](https://www.sciencedirect.com/science/article/pii/S1532046418301345)