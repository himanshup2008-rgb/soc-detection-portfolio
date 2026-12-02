Building a SOC home lab for SC-200

I spent a while getting ready for SC-200, and the hands-on work is what made it stick. Reading covered the concepts. Building the thing is what made them hold.
Setup was an Azure subscription running Microsoft Sentinel, onboarded into Microsoft Defender XDR, sitting under a Microsoft 365 E5 trial. For data I used a training lab published on GitHub that deploys as an ARM template and seeds a workspace with sample logs.

1. Getting the lab deployed

It took six goes.
First I couldn't find the deploy button on the repo page. Then the sign-in failed with AADSTS50058: login_required. Fixed that and hit AADSTS135016: FIDO sign-in is disabled via policy. Got past that and the resource group refused me: "You don't have authorization to perform action 'Microsoft.Resources/deployments/validate/action'", which turned out to be a permissions problem on the subscription rather than anything to do with the template. Then the deployment failed because my trial wasn't allowed in the region I'd picked. When I went to change the region in azure, the form kept filling in the old one even after I'd deleted the workspace and made a fresh one somewhere else.
It deployed in the end. Sentinel then refused to do anything useful until I onboarded it to Defender, which the error message did not make obvious.
The sample data also didn't turn up when I expected. For a while only one table had anything in it at all. The rest arrived later, after I enabled UEBA, including a custom log tables I wasn't expecting.

2. Detection engineering in Sentinel

I built a scheduled analytics rule against a sign-in log table, filtering on the outcome and severity fields. That forced me to work out several things properly: event grouping versus alert grouping and when each applies, incident correlation settings, and alert suppression.
Suppression I configured after reading about it. Nothing actually got suppressed, since the workspace hadn't produced any alerts to suppress, but I set the rule up and know how the behaviour works.
I also created a watchlist and pulled from it with _GetWatchlist(), enabled UEBA and saw my ingestion volume climb, and looked at the MITRE ATT&CK coverage matrix to see where my detections sat against it. Automation rules and how they attach to Logic App playbooks came out of the same work.

3. Hunting with KQL

The operators I used: take, count, project, where, summarize count() by, order by, distinct, getschema. I read about several others while working through practice assessments.
What I took from writing them was the behaviour you only notice when a query returns the wrong thing. 'contains' matches substrings while 'has' matches whole terms, so swapping one for the other changes your result set substantially. bin() buckets timestamps so you can group by interval. A TimeGenerated > ago() filter still matters even with the portal's time picker, because the picker doesn't follow a query into a saved rule.
A good share of my time went on debugging. "Operator source expression should be table or column" almost always meant I'd left a pipe where a table name should be. Several early failures were me querying tables that existed perfectly well but held no data, which looks identical to a broken query until you check.

4. Working through the portals

a. Defender XDR, in my own tenant. The Action center, Defender suppression rules against alert policies, custom detection rules (which need ReportId and AccountUpn if you want to mark a user as compromised), the device Timeline tab, and automation levels.

b. Defender XDR, in a TryHackMe room. An hour of access to a tenant with a real onboarded device, which let me work the incident queue, the incident graph, the shared hunting queries and the device inventory properly.

c. Purview. I went through this after mapping out where everything lived. Insider Risk Management first, which blocked me on permissions before it would open, then templates, triggering events, the fact that indicators are switched off by default, and pseudonymisation. After that DLP policies and how they scope to locations, the alerts view, and audit search.

d. Entra ID Protection. I found the Risky users and Risky sign-ins pages, though my tenant was too new to have generated anything for them to show. The distinction I took from it: user risk gets remediated with a password change, sign-in risk with MFA.

e. e. Tenant and licensing. I set the E5 trial up myself after the developer program sign-in wouldn't work, and read the cancellation terms before committing. Added the Defender for Identity and Defender for Cloud Apps trials on top. Spent time in Email & collaboration, Identities and Cloud apps. Endpoints wasn't in settings to begin with and turned up once the licensing propagated, which is where I went to run the device onboarding.

5. What I couldn't get working

Onboarding my own PC to Defender for Endpoint failed with:

Unable to start Microsoft Defender for Endpoint Service.
Error message: The service name is invalid. (Error Id: 15, Error Level: 1)

My machine runs Windows Home, which doesn't ship the MDE service. Pro, Enterprise or a VM is what's needed. The onboarding package and configuration sat in my own tenant, but with no device successfully onboarded I used the TryHackMe room when I wanted to work an incident against a live endpoint. Investigation packages, live response and device isolation are therefore things I know from reading rather than from running them against a machine of my own.
