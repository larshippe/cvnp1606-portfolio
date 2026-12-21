# Overview
This file contains the answer to five questions for the next person that will approve or review my work.

### What changes are you making?
Adding an app to the autopilot which will add the app to every enrolled device in the group as soon as possible.
### What devices or users are affected?
Currently, the pilot group to keep the troubleshooting load small if things go wrong.
### What is the pilot approach?
The smallest group that will receive the app is low risk employees who know how to troubleshoot. They will receive the app and, if things go wrong, will submit a report with their findings to help fix the rollout.
### What does success look like?
The app is successfully installed, stays installed, the detection rule finds it properly, no errors in any software, and users confirm the app launches and works.
### What is the rollback plan?
If the app causes problem the app detection will stay in place to find the app, but it will no longer install, instead it will be configured to uninstall the app in the background on all pilot devices.
