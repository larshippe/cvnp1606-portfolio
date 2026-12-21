# Overview
This file will contain four scenarios in the ACME corporation and each one will have a deployment method attached. I will have to explain why I chose the method I did.

### New Hire receiving a laptop on their first day at the ACME office
Method selected: User-Driven

Reasoning: The laptop is being sent to a new hire on the first day in the office. They set up the laptop and sign into account using their Entra ID credentials.

### Shared kiosk device in the ACME break room with no assigned user
Method selected: Self-deploying

Reasoning: A self-deploying Autopilot device doesn't get an assigned user which is perfect for a kiosk in a public space.

### Remote employee receiving a pre-staged laptop shipped from the Nexus warehouse
Method selected: White Glove

Reasoning: The laptop is set up before its sent which is the first part of White Glove provisioning. They set it up and when the laptop is sent over, the user finishes the rest of the setup.

### Replacement laptop for an existing employee whose primary device failed
Method selected: User-driven

Reasoning: The scenario doesn't state that it's pre-staged or that they're remote. In this case they are getting a new laptop which is the same as getting a new laptop as a new hire. They sign in with their Entra ID, and once everything has resynced, they can continue their work.
