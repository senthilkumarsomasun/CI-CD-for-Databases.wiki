#DORA Metrics

DORA outlines the keys to a successful database change management process as including all relevant 
teams with:
• Collaboration
• Communication
• Transparency


# 9 Metrics DevOps Teams Should Be Tracking
metrics to track and then figure out where to focus your efforts.

# DORA’s Four Key Metrics

## Speed Metrics
**1 . Lead Time**

 How long does it take to get from code check-in to code in production?

 **2. Frequency**

 How often do we deploy code?

## Stability Metrics
 **1. Change Fail Rate (% of changes that fail)**

 Does the code cause an incident or require human attention?

 **2. Time to Restore**

 How long does it take to get back up if there is a problem?


![](https://github.com/senthilkumarsomasun/CI-CD-for-Databases/blob/main/documents/dora.jpg)

Track 9 DevOps Metrics in Your Scorecard
1. Deployment Frequency 
How often is your team deploying new code? Set a goal based on what you expect, for example, “This 
metric should trend up or remain stable from week to week.” 
Remember the Database
One mistake teams often make when measuring deployment frequency is to only track the application 
code component of a software product or service. Sometimes deployments will only update the 
application component, but according to a recent survey, more than half (57%) of all application changes 
require a corresponding database change.2
 It’s important to measure deployment frequency for updates 
that include both a change to the application and the database. 
Visibility into Database Deployment Frequency
It’s not uncommon for teams to struggle with getting visibility into the speed at which the database 
changes are deployed. Database releases are often still managed through ticketing systems and performed 
by separate shared database services teams that manually review and deploy database changes. The 
process is opaque and hidden behind an SLA. 
As a first step, it’s important for teams to break down these barriers and really understand the deployment 
frequency of database code changes; the comparison of this value against the deployment frequency 
of application code changes can be a good initial indicator that the database release process is in fact a 
culprit in a slow application release velocity. 
2. Change Volume 
How many user stories and new lines of code are being deployed? This should include everything you code, 
including the app, database, infrastructure, and configurations. IBM uses lines of code (LOC) and considers 
the complexity of the change, as well.
High values are generally worse to see here than low values for this metric. High values mean that the 
changes may be piling up too much and you should consider performing more frequent, smaller releases. 
Your change volume average might start out quite large until you can reduce the work into smaller features 
sets over time.
3. Lead Time
How long does it take to get from code check-in to code in production? This is the cycle time from when 
new code starts development to when it successfully gets deployed into production. Cycle time is an 
important indicator of efficiency in the process — when tracked using value stream mapping, it can help 
the team to visualize areas in the process that need improvement, such as handoff times between work 
centers. Lead time should decrease as the team gets a better hold of the lifecycle.
4. Change Fail Rate (or percentage of changes that fail) 
What is the percentage of deployments which have caused an outage or negative user reaction? DevOps 
practices emphasize building quality in from the beginning to reduce this metric over time. It’s important to 
view change fail rate together with change volume. If the change volume is low or has remained the same 
but the percentage of failed deployments has increased, it’s a sign of an issue somewhere in the process.
5 9 METRICS DEVOPS TEAMS SHOULD BE TRACKING
IDC estimates the average cost of a critical application failure per hour is $500,000 to $1 million.3
 A 
Dimensional Research survey found that 84% of enterprises experienced serious production issues 
because of database change errors—and 55% say it took more than half a day to resolve the production 
issue.2
 It’s not surprising that database changes are often the culprit in failed deployments—after all, 
as mentioned, they are managed via shared service and are usually subject to a manual, error-prone 
deployment process. To eliminate database deployments as a root cause of failed deployments, teams 
should look for solutions that have automated database code checks and make it easy to find the issue to 
quickly roll it forward or backward.
5. Mean Time to Recovery (MTTR) 
When a failure does occur, how long does it take the team to recover from the issue? The IBM team states 
this is a “true indicator of how good [the team is] getting with handling change.” Spikes in MTTR are fine 
for complex issues the team has never encountered before, but the overall trend for this metric should 
decrease over time. 
With a lot of moving parts, something inevitably goes wrong when building and deploying software. As 
teams accelerate software delivery, it’s important to plan for failure. The true measure of agility is how long 
it takes to resolve issues once they occur. To achieve agility, teams require a high degree of transparency 
and strong coordination, enabling them to quickly and effectively resolve and recover from issues. 
Efficiently recovering from failure requires planning and process execution from the application, database, 
and infrastructure stakeholders. Database change errors are often at the heart of production issues — 
given that the database is often a shared service that supports many applications, it’s important that teams 
have proper visibility and traceability into database code releases.
6. Customer Ticket Volume 
This is a basic indicator of customer satisfaction and an insightful metric to track. From the IBM team’s 
own defined success criteria, the goal of their DevOps transformation was to ship more frequently without 
causing customer outages, and the number of tickets generated by users is a good indicator of how well 
they’re doing in achieving that goal.
7. Percent Change in User Volume
The number of new users signing up, interacting with the service and generating traffic. Tracking this 
metric can help ensure that your infrastructure is able to meet demand. 
8. Availability 
Were any SLAs violated? What is the overall uptime for the product or service? If you can maintain healthy 
uptime even given fluctuations in user volume, you’re tracking pretty well.
9. Performance (Response Time) 
This metric should remain stable irrespective of % change in user volume or any new deployment and 
indicates that the product or service is operating within predetermined thresholds.
