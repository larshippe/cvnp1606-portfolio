## Prioritization:

First: [Ticket A](https://github.com/larshippe/cvnp1606-portfolio/tree/main/midterm-service-desk/ticketA). Account lockout effects the whole shift instead of just an individual which stops work from happening entirely.

Second: [Ticket C](https://github.com/larshippe/cvnp1606-portfolio/tree/main/midterm-service-desk/ticketC): There is a hard deadline here. This ticket must completed within 2 hours since receiving it.

Third: [Ticket D](https://github.com/larshippe/cvnp1606-portfolio/tree/main/midterm-service-desk/ticketD): A machine that doesn't have internet access cannot work which stops the work flow. The others are more pressing matters. Ticket A is a whole shift and Ticket C is time sensitive.

Fourth: [Ticket B](https://github.com/larshippe/cvnp1606-portfolio/tree/main/midterm-service-desk/ticketB): A slow machine is the lowest priority. It needs to be fixed but the others stop work. This just slows it.

## Ticket A -- Tools Used:
* Administrator PowerShell window -- Get-LocalUser
* lusrmgc.msc (Local Users and Groups)
* Event Viewer -> Windows Logs -> System -> Filter by Event Id 4740 and 4625

## Ticket C -- Tools Used:
* Device Manager
* Windows Update for updating drivers

## Ticket D -- Tools Used, findings, message to Marcus:
* Powershell
* This shows that while the IP is normal and everything is correct within here, the file share server is unreachable from Marcus' PC. This needs to be escalated as I could not fix it with the permissions that I have.
### Message to Marcus
Hello Marcus,

We have found a configuration issue within your device which is stopping your device from working properly. In 1 hour a technician will connect with you to resolve the issue. Once the issue is resolved we will notify you when you are able to access the shared files again.

Have a pleasant day, ACME IT Department

## Ticket B -- Tools Used & Before and After:
* Task Manager
* Resource Monitor
* Task Scheduler
### Before
Desktop Window Manager at top of CPU usage, high in Memory usage
VMtools at high usage within startup apps on task manager
In task scheduler there is a log-in script which starts onedrive.
### After
Disabled VMtools in task manager to free up computing power.
