# windows-log-security-analysis-using-event-viewer

## Project Overview

This project demonstrates basic SOC (Security Operations Center) investigation skills using Windows Security Logs in Event Viewer.

The objective was to analyze authentication-related events, identify suspicious activities, and correlate security events such as:
- Successful logons
- Failed logon attempts
- Account lockouts

The analysis helps understand how Windows records authentication activity and how security analysts investigate potential threats.


## Tools Used
- Event Viewer
- Windows 10
- Windows Security Logs



## Skills Demonstrated

- Windows Event Log Analysis
- Event Correlation
- Security Monitoring
- Authentication Investigation
- SOC Analysis
- Threat Detection
- Incident Documentation
- Windows Security Event IDs


## Log Structure Overview

Each event log entry contains the following important fields:

•	**Event ID**: Identifies the type of activity 

•	**Level:** Indicates severity (Information, Warning, Error) 

•	**Date & Time**: Shows when the event occurred 

•**Source**: Specifies the component that generated the event 

•**Description**: Provides detailed information about the event

**. Key Event IDs Analyzed**


| Event ID | Description |
|----------|-------------|
| 4624 | Successful Logon |
| 4625 | Failed Logon Attempt |
| 4740 | Account Lockout |


# Event Analysis

## Event ID 4624 – Successful Login

### Description
This event indicates a successful logon to the system.

<img width="940" height="490" alt="image" src="https://github.com/user-attachments/assets/af1120de-a4db-46c6-9b06-e9332e261aba" />

### Findings
- Account: VASIKARANRAJAS
- Logon Type: 5 (Service Logon)
- System: vasikaranraja

## Incident Description
On April 12, 2026 at 16:16:47, the system recorded a successful logon event (Event ID 4624).

## Who Logged In
•	The account VASIKARANRAJAS was used for authentication. 

 ## Type of Logon
•	The logon type was Type 5 (Service Logon). 

 This means:
•	A Windows service (not a human user) used this account to start or run. 

## What Actually Happened
•	A background service attempted to authenticate using the account VASIKARANRAJAS 

•	The authentication was successful 

•	The service was allowed to run under that account 

## Interpretation
This is normal system behavior, where:

•	Services run using user credentials 

•	Windows logs it as a successful logon 

## conclusion

A Windows service successfully logged in using the account VASIKARANRAJAS, and no failure or attack is indicated in this specific event.


<img width="940" height="468" alt="image" src="https://github.com/user-attachments/assets/3cec8bec-8580-4281-a3ea-ef8b9befca9c" />


## Event ID 4625 – Failed Login Attempt

### Description
This event is generated when a login attempt fails.

**Event ID 4625** – Failed Login Attempt

•**Description**: This event is generated when a login attempt fails. 

• **Analysis**: It may occur due to incorrect passwords or unauthorized access attempts. 

•	**Security Insigh**t: Multiple failed attempts could indicate a brute-force attack.


### Findings
- Target Account: Admin
- Logon Type: 2 (Interactive)
- Computer: vasikaranraja

### Analysis
An interactive login attempt failed due to invalid credentials.


<img width="940" height="482" alt="image" src="https://github.com/user-attachments/assets/95e872a2-ae57-4d8b-8049-fb4ac8af07b5" />

<img width="940" height="463" alt="image" src="https://github.com/user-attachments/assets/121b7395-d465-468f-8dee-5a039298a0ea" />




## Incident Description
On April 12, 2026 at 16:27:07, the system recorded a failed logon attempt (Event ID 4625).

##  Account Involved
•	Target Account: Admin 

•	This is the account that someone attempted to log into. 

## Logon Type
•	Logon Type: 2 

 This means:
 
•	An interactive logon attempt (someone trying to log in directly at the machine, like via keyboard/login screen) 

##  Source System
•	Computer Name: vasikaranraja 

•	The attempt happened locally on this machine. 

## What Actually Happened
•	A login attempt was made to the Admin account 

•	The authentication failed 

•	The system blocked access and logged the event 

##  Possible Reasons
•	Incorrect password entered 

•	Wrong username or account issue 

•	Unauthorized user trying to access the system 

•	Misconfigured script or cached credentials 

## conclusion
Someone (or something) tried to log into the Admin account interactively but failed.

This could be normal (user mistake) or a potential security concern if the user make the credentials guessable


## Event ID 4740 – Account Lockout

### Description
This event indicates an account lockout.

### Findings
- Account: john.doe
- Source Computer: WORKSTATION-01
- 
### Analysis
The account was locked after multiple failed login attempts.


<img width="1030" height="686" alt="image" src="https://github.com/user-attachments/assets/821db3ed-9560-4335-8007-7308d0d92212" />


##  Affected Account
•	Username: john.doe 

•	This is the account that got locked due to multiple failed login attempts. 

##  Source of the Issue
•	Caller Computer Name: WORKSTATION-01 

•	This means the failed login attempts originated from this machine. 

##  System Context
•	The action was recorded by the system account: 

o	**Account Name**: SYSTEM

o**	Domain**: NT AUTHORITY 

•	This indicates Windows itself enforced the lockout based on policy. 

##  What Likely Happened

•	Multiple incorrect password attempts were made for john.doe 

•	The system’s account lockout policy threshold was exceeded

•	As a result, the account was automatically locked 

##  Possible Causes

•	User entered wrong password repeatedly 

•	Stored credentials (e.g., in a service or mapped drive) are outdated 

•	Background process or script using old password 

•	Potential brute-force attempt from WORKSTATION-01 

## Analyst Conclusion
This event indicates a security control working as expected (account lockout policy), but requires investigation to determine:

•	Whether it was user error or 

•	A potential security threat

## Event Correlation Summary

## 1.	Event ID 4625 – Failed Logon 

o	An attempt was made to log into the Admin account 

o	The login failed (likely due to incorrect credentials) 

o	Logon Type 2 indicates a direct/interactive login attempt

## 2.	Event ID 4740 – Account Lockout

o	A user account (e.g., john.doe in earlier example) was locked out 

o	This happened after multiple failed login attempts

o	Indicates enforcement of account lockout policy 

## 3.	Event ID 4624 – Successful Logon 

o	A service successfully authenticated using account VASIKARANRAJAS 

o	Logon Type 5 shows this was a background service, not a user login 


## Final Analysis
•	There were failed login attempts targeting an account (Admin) 

•	These repeated failures likely contributed to an account lockout event 

•	Meanwhile, a separate successful service logon occurred, which appears normal and unrelated

## Security Interpretation
•	The failed attempts + lockout suggest: 
o	Possible user error (wrong password) 
o	OR a brute-force / unauthorized access attempt

•	The successful service logon: 
o	Appears legitimate system activity 
o	No direct indication of compromise

## Recommended Actions
•	Verify with user if login attempts were legitimate 

•	Check for multiple 4625 events (pattern analysis)

•	Identify source of failed attempts 

•	Reset passwords for sensitive accounts if needed 

•	Monitor for: 
o	Repeated failures 
o	Unusual login times 
o	New services or processes 

##🧾 Final Conclusion 

The system experienced failed login attempts that led to an account lockout, which may indicate either user mistakes or a potential brute-force attempt, while a separate service login occurred successfully and appears normal.
















 



 


