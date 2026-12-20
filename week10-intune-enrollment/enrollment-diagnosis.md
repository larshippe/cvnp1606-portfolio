AzureAdJoined   : YES
WorkplaceJoined : NO
DomainJoined    : NO
MdmUrl          : (blank)

These values that are returned from dsregcmd /status show that the device has been registered within Entra
(as shown with AzureAdJoined) but it has not been logged into a user. However, the concerning part here is
the blank MdmUrl which shows that the verification for the device never happened because the device had no link
to look at the register itself and down the apps and other things required by policy.

The root causes of this are either the signed in user has no Intune License assigned to them which breaks Intune
or
The tenant MDM auto-enrollment doesn't include this user for whatever reason. 
Checking the MDM auto-enrollment can be done by: 
Intune admin center -> Devices -> Enrollment -> Windows tab -> Automatic Enrollment.
If the Enrollment scope doesn't say All or a group that contains the user, you have found your problem.
Once the Enrollment scope is fixed you need to resync the enrollment by:
Settings -> Accounts -> Access work or school, then rerun dsregcmd /status 
and confirm that the MdmUrl line is populated with a link and the device appears within Intune.
