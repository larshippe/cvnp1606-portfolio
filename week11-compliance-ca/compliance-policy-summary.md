## Step 2:

Created a policy named ACME-Windows-Baseline-Compliance, no description.

Went into Compliance Settings and expanded System Security and configured BitLocker to be required, Minimum OS version at 10.0.19041, and Microsoft Defender Antimalware to required. Actions for noncompliance was left default. I then added the ACME-Pilot-Devices to the group.

Then I navigated to Device Status through Devices -> Compliance Policies -> your policy -> Device Status. This showed me if the enrolled devices are enrolled or not. Not evaluated on a freshly made policy is to be expcted.

## Step 3:
BitLocker -- Fail: This was done in a VM environment where failure is expected as they do not typically have bitlocker enabled.

Minimum OS version -- Pass or Fail: This entirely depends whether the VM was updated. I used [alternate screenshots](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week11-compliance-ca/alternatescreenshots/compliance-per-setting-status.png) and it states that the Minimum OS version was complaint.

Defender Antimalware -- Pass or Fail: The VM used in the screenshot states that Defender was enabled. On most baselines for the VMs in this class, it should be active.

## Step 4:
I followed the steps listed in the lab guide which are as follows:

1. Go to Entra ID -> Conditional Access -> New Policy
2. Name the policy: ACME-Require-Compliant-Device-Report
3. Under Users: click Selected users and groups -> Users and groups -> search for and select your test user account only. Do *not* include All users in a student tenant.
4. Under Target resource: select Select resources -> choose Office 365
5. Under Grant: select Grant access -> check Require device to be marked as compliant -> click Select
6. IMPORTANT -- Enable policy: Set the toggle to Report-only. Do not set it to On. In report-only mode, Intune evaluates each sign-in and logs what would have happened without blocking anyone.
7. Click Create.

After this you sign into office.com with the test account and monitor the sign in logs within Entra. Because we set the policy to be Report-only, it won't block it but it will report a failure to be complaint on part of the test account.
