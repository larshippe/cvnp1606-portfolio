Emily Park has queried 3 questions to us on the technician team. They are as follows:

## 1. What would Emily Park experience if the CA policy were switched from report-only to enforced and she tried to open Outlook from her unmanaged device?
Report-only within Entra means that whenever a noncompliant device triggers the policy, it won't block the device from accessing the resources, but instead it will report it within the admin console in a log. In this hypothetical scenario where we swap the policy to Enforced, Emily Park would try to sign into Outlook from this unmanaged device and proceed to be blocked. Her unmanaged device isn't recognized by Entra or Intune and therefore cannot be compliant in anyway which blocks access to Outlook.

## 2. What is the correct technician response when Emily calls the helpdesk?
The correct technicain response when Emily calls the helpdesk is to ask what device she was using at the time of the sign in. If she reports a different device, inform her of the switch to enforced policy and to enroll her device in Intune. If she attempted to sign in on a device that is enrolled but non-complaint, we need to create a ticket to fix her machine and make it policy complaint. In the final case that she cannot enroll a device, a security exception needs to be considered.

## 3. Why is report-only mode the right first step before ACME enforces this policy across all users?
Report only is the right step in this scenario because it will help us fix the issues of policies being violated for some reason and bringing all machines to a complaint status without blocking the users of their work devices. This is great for first steps and troubleshooting.
