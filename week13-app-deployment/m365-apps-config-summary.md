
# Overview 
###### Disclaimer: This file contains links to screenshots provided by the instructor in the case an Intune trial could not be acquired in time for the assignments so a first hand experience was not achieved here.
This file describes what update channel ACME should use within Microsoft 365 and which apps to use in here.
### Which channel should ACME use and why?
ACME doesn't require constant updates (Current Channel) on their software. In-fact, constant updates could break things or disrupt workflow with new features. On the other hand, [Monthly Enterprise Channel](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week13-app-deployment/alternatescreenshots/m365-apps-channel.png) updates once a month on the 2nd Tuesday of the month. For ACME this is the best option. It's predictable and on a schedule. Backups can be made for Patch Tuesday if things break and you can be prepared for it.
### How updates are governed in Intune
The updates are governed within Intune through the [update channel setting](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week13-app-deployment/alternatescreenshots/m365-apps-channel.png). It'll determine whether you get immediate day-of updates or scheduled updates. Under the channel selection is additional settings to select. You can select if other versions are removed, whether to select the latest version or a specific version and then the specific version you want if you selected that.
### Do app configuration policies apply separately from the deployment policy?
Yes. The deployment policies will ship the app to the machines with set parameters. When they arrive onto the device, the app configuration policies will configure them to be compliant.
### What should a support technician check if M365 fails to install an app?
Checking the MDM console to make sure that a device is properly configured to allow the app to install on the device.
