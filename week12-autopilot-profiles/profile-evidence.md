# Overview
This file goes over the profile created in the lab. Due to being unable to obtain an Entra/Intune trial in time, this will follow the [screenshots provided by the instructor](https://github.com/larshippe/cvnp1606-portfolio/tree/main/week12-autopilot-profiles/alternatescreenshots) to complete it.

### What the profile enforces and what business need it addresses
The profile shown in the [screenshot](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week12-autopilot-profiles/alternatescreenshots/profile-settings.jpg) manages the screen timeout policy. In this setting it is set to when plugged in, turn display of after 900 seconds even while it's plugged in. This fills the business need of letting a device rest after 15 minutes (900 seconds) so the screen doesn't get burnt or they have to replace it.

### Which group or filter it targets and why that scope is appropriate
It targets the [pilot group](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week12-autopilot-profiles/alternatescreenshots/profile-assignment.jpg). It targets this scope because it's a new policy that's being assigned to a group and will be tested. That's what the pilot group is for. You assign policies to the pilot group and make sure that they don't conflict or cause problems before they get moved to the rest of the rollout.

### How you verified the profile applied
Within Intune you can navigate from the Intune home page -> Devices -> "name of device you're assigning the profile to" -> Device configuration. From there find the [profile you're looking for](https://github.com/larshippe/cvnp1606-portfolio/blob/main/week12-autopilot-profiles/alternatescreenshots/device-profile-status.png) and check to see if assigning it was successful.

### What the support impact would be if this profile were missing or misconfigured
The support impact this would have would vary depending on how long screens are left on and the type of screen they use. If the screen they use has burn-ins quite commonly, it could have large support impact as they need to fix the screen or replace it to not interfere with work. This costs money and time which is a negative to the business. 
