# Overview
This folder contains the steps described in the lab guide and uses the [screenshots provided by the instructor](https://github.com/larshippe/cvnp1606-portfolio/tree/main/week12-autopilot-profiles/alternatescreenshots) to give examples.

## Procedure to create a new profile within Intune.
1. Intune admin center -> Devices -> Configuration -> + Create -> New Policy
2. Platform: Windows 10 and later, Profile type: Settings Catalog
3. Click Create
4. On the config page click Add Settings and type in screen timeout (or the setting you're looking for). Select it and configure the value to [900 seconds.](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week12-autopilot-profiles/alternatescreenshots/profile-settings.jpg) (or whatever value you're looking for in the setting)
5. On the [Assignments tab](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week12-autopilot-profiles/alternatescreenshots/profile-assignment.jpg), click Add groups to target a specific Entra group or Add filter to filter the policy for a specific scope like Windows 11 only.
6. Click Next through Review + create and then Create to publish the profile.
7. After this navigate to: Intune admin center -> Devices -> All devices -> "name of device you are trying to test" -> Device Configuration
8. From here you will see a [list of all the devices that succeed, are pending, failed, or have a conflict and the amount of each.](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week12-autopilot-profiles/alternatescreenshots/device-profile-status.png)
9. Repeat these steps for any other setting you need to assign to a group (using Entra ID) or a specific type of device (using filters on creation).
