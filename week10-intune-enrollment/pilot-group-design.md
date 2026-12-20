## Introduction
This document includes the steps for a phased rollout plan for 50 ACME endpoints (employees, executives, technicians).

## Wave Composition
Each wave of a rollout needs to follow a risk format. Wave 1 should be rolled out to the lowest risk employees,
while Wave 4 needs to contain the highest risk and most important employees in the rollout.
It needs to follow this format because if in Wave 1 you rollout an update to an executive or
someone who requires their machine to be in uptime all the time and something goes catastrophically wrong,
you are now down an important piece of the machine and will stall the business and lose money.

Wave 1 (pilot phase) : Lowest risk employees. This includes IT staff and lab technicians, people who know how to diagnose a problem
and write a report with what is going wrong. This group also includes people who can diagnose and possibly fix the problem
themselves.

Wave 2 (beta phase) : After the pilot phase is the beta phase in Wave 2. This beta phase will contain employees who
are not of the highest priority but cannot fix the machine themselves. 
This would include newer employees 
and other employees who do not know how to fix the machine or diagnose it themselves 
but will not significantly impact the workflow if they are out of the flow

Wave 3 (final testing phase) : After the beta phase is the final testing phase.
Problems that have been showing up within the previous waves have been patched out at this point
and can be rolled out to the largest group of people. 
These are semi-important employees who cannot troubleshoot the machine themselves
and are relatively important to the business, but not crucial if a few go down. 
This is tied for the most important step against the last step. The largest amount of people are being affected here
and you need to be ready to solve any additional problems come your way. This will is to iron out any remaining bugs before
the final step.

Wave 4 (concluding rollout phase) : After the final testing phase has ironed out the rest of the problems,
it can be pushed to the most important employees who need the highest uptime on their devices compared to the rest of the business.
These include executives, point-of-sale systems (systems used for customer transactions), 
and employees with specialized software that might conflict with the deployment.

Once you have completed these steps with minimum hiccups you will have completed the rollout.

## Advancement criteria
This sections describes the criteria to move on from one wave to the next one.

Wave 1 (pilot phase) : This is your most lax stage. 
Your first attempt at the rollout will most likely contain lots of problems and bugs with machines.
This is the stage to fix them. Once around fewer than 5% of machines in the rollout are non-compliant,
you can move onto the next phase of the rollout and fix as you go. 

Wave 2 (beta phase) : This phase is similar to the first phase. More of the rollout is being released
and previous bugs were fixed. This has the same fewer than 5% of machines requirement as previous bugs are fixed
and the devices here are still lower risk.

Wave 3 (final testing phase) : This is where things are starting to get tightened up.
This phase has higher risk individuals within the rollout and more of them as well.
This phase will prepare your rollout for the final harshest phase,
and because of that has a requirement of 1% or less of machines being non-compliant.
Bugs need to be fixed here before getting to the most important step of the rollout.

Wave 4 (concluding rollout phase) : This is the final phase and has no requirements. All of the requirements beforehand
were leading up to this point in particular because the final phase contains the highest risk individuals
with machines that need near constant uptime. Once all machines and problems are fixed you can officially conclude the rollout.

## Rollback signal
This section describes when you should abort the rollout or pause it before proceeding onto the next week.

In general if your advancement criteria are not met, you do not move on.
If roughly more than 20% of machines do not work in the current wave, you pause the rollout or rollback.
Having a backup to rollback to is integral to updating the machines of the business 
and is exactly why there are pilot machines. If you updated every machine at once and something went catastrophically wrong
the amount of backups you would need to do at once and save would be not good.
Having a small sample size to test and then rollback if something goes wrong is the best way for rollouts.
