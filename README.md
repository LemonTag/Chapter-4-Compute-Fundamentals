# Chapter-4-Compute-Fundamentals
Lab Work for Mad Hat
INTERVIEW STORIES THIS CREATES
1. Walk me through how you would review a deployment before it goes to production.

I would prioritize the exposed URL first because it could contain sensitive information or credentials that an attacker could use to gain access. I prioritize active security threats over configuration and compliance issues. I would focus on exposure first, then identity and network security, and finally less urgent configuration issues like the wrong region.

2. You find four or more issues at once. How do you decide what to fix first?

My approach: Exposure beats hygiene. Active threats beat potential threats.

I would prioritize the exposed URL first because it could contain sensitive information or credentials that an attacker could use to gain access.


3. What is a managed identity and why does it matter?

A managed identity allows an Azure resource to authenticate to other Azure services without storing credentials in configuration files.

4. How would you prove a storage container is actually exposed rather than just misconfigured?

If you can list or receive files from a storage container without authentication then it proves it was exposed. The misconfiguration of files from storage container is when the settings don't follow the security requirements issued by the organization.


5. "Tell me about a time you had to block or push back on something." You blocked a ship. That is the story.
I have experience moderating Twitch streams, where I've had to block people who repeatedly violated community rules or appeared to be bots. I would look at their behavior, determine whether they were legitimate viewers or suspicious accounts, and take action when necessary. Sometimes that meant blocking someone to prevent spam or protect the community. I learned that it's important to recognize suspicious activity and act on it rather than ignore it just because it might be inconvenient.


## Scenario
2 to 3 sentences. What was the situation and what question did the investigation answer? Frame it like a work ticket, not homework.
A intern shipped a new notification service on a Friday when everyone mostly went home. We have to go in and review it against the production before the service is  deployed.

## Environment
One list: platform, services, tools, access level. Honest framing: "live multi-user Azure training tenant, Reader access."
Live multi-user Azure training tenant Platform: Microsoft Azure Environment: Live multi-user Azure training tenant Service: Azure Portal Tools: Azure Portal, Azure Active Directory (Microsoft Entra ID) Access Level: Reader access

## Investigation
The core. Numbered steps IN YOUR OWN WORDS: what you looked at, what you found, what you concluded at each step. 6 to 12 screenshots of meaningful moments (portal views, query results, before/after).
I'll be using the the review route to find what the intern did wrong.
I went in the func-inter-notify and I see that the location is all the way in Australia East
<img width="1400" height="434" alt="Screenshot 2026-11-30 182229" src="https://github.com/user-attachments/assets/bca12976-b2ee-49b6-bea5-d4d0ed2c5eda" />

After finding the where the intern posted it but now I'm seeing that there was no identity of this intern so I'm now looking up who this person is. I went into the identity and found the production app they were using. 
<img width="1630" height="430" alt="Screenshot 2026-11-30 184554" src="https://github.com/user-attachments/assets/bbf4f368-2483-4a05-9c49-37f71ce9752c" />








## What broke / what surprised me
The most credible section in the document. Dead ends, wrong guesses, the thing that took an hour. Employers know real work is messy. This section separates you from certificate collectors.

## Findings and recommendations
What you determined, plus 2 or 3 recommendations as if you were reporting to the resource owner.

## What I learned
3 to 5 bullets. At least one technical, one "what I'd do differently."









