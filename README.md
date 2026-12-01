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
An intern deployed a new Azure notification service, func-intern-notify, on Friday afternoon. Before the service can move into production, a security review is required to identify configuration problems, publicly exposed resources, and potential access risks.

## Environment
Platform: Microsoft Azure
Environment: Live multi-user Azure training tenant
Services: Azure Function App, Azure Storage Account, Microsoft Entra ID
Tools: Azure Portal
Access Level: Reader access

## Investigation
The core. Numbered steps IN YOUR OWN WORDS: what you looked at, what you found, what you concluded at each step. 6 to 12 screenshots of meaningful moments (portal views, query results, before/after).

Step 1 – Review the Function App location
I started by opening the intern's Function App, func-intern-notify, and reviewing its configuration.
I discovered that the application was deployed in Australia East rather than the expected production region.
The resource was deployed in an unexpected geographic region.<img width="1400" height="434" alt="Screenshot 2026-11-30 182229" src="https://github.com/user-attachments/assets/bca12976-b2ee-49b6-bea5-d4d0ed2c5eda" />



Step 2 – Investigate the application's identity
Next, I investigated the application's identity configuration to understand what identity the Function App was using.
I reviewed the identity information and located the production application associated with the investigation.
<img width="1630" height="430" alt="Screenshot 2026-11-30 184554" src="https://github.com/user-attachments/assets/bbf4f368-2483-4a05-9c49-37f71ce9752c" />

Step 3 – Investigate the storage account
I moved to the intern's storage account and inspected its containers to determine whether any information had been exposed.
I found a container named intern-notes.<img width="1326" height="445" alt="Screenshot 2026-12-01 153659" src="https://github.com/user-attachments/assets/e0f5ac9b-d196-4cd6-accd-0838ebe4e784" />
<img width="1715" height="476" alt="Screenshot 2026-12-01 153821" src="https://github.com/user-attachments/assets/6b397fd2-7046-452c-bd5c-ea98f8be8deb" />

I opened the notes.txt file inside the intern-notes container and inspected its contents.
The file contained a URL that appeared to be accessible publicly.
I opened the URL to verify whether the information could be accessed without authentication.
The URL allowed access to the resource without the expected authentication restrictions.
<img width="1800" height="778" alt="Screenshot 2026-12-01 154225" src="https://github.com/user-attachments/assets/de3c9050-5a64-4cda-82c9-5e32bc4f6b06" />
and this is what I see when I open the url that anyone can see <img width="406" height="115" alt="image" src="https://github.com/user-attachments/assets/5bbf740c-62d9-4a6b-97cc-08381fb8332d" />


Step 5 – Review public network access
I returned to the Function App and inspected its Networking settings.
I discovered that Public Network Access was enabled without restrictions.
The Function App had unnecessary public network exposure.
<img width="1427" height="466" alt="Screenshot 2026-12-01 154810" src="https://github.com/user-attachments/assets/aad0fe25-9075-4fc6-b40d-3c32a3cbc916" />

That's where I found that their were no restrictions This service was built to run scheduled jobs, exactly like the production one, and it never needs to answer an inbound request from anyone. Its front door should not exist at all. <img width="817" height="611" alt="image" src="https://github.com/user-attachments/assets/21d81a15-18f4-48d1-ad5c-1ec316bca525" />

Step 6 – Identify the security risk
The investigation revealed that the intern's deployment had multiple security concerns:
1. The Function App was deployed in an unexpected region.
2. The storage container contained a publicly accessible URL.
3. The Function App had unrestricted public network access.
4. The application's identity and permissions required further review.



## What broke / what surprised me
This is where I would keep your personal experience. It makes your report more believable.

I initially struggled to understand the URL inside the intern's notes and why it was important. It took some investigation to understand how publicly accessible resources could create an entry point for attackers.

What surprised me was how a seemingly small configuration mistake could create a much larger security risk.

I also realized that allowing access by default without considering whether it is necessary can create opportunities for unauthorized users to access company resources.

Another thing this investigation made me think about was the importance of access management and Privileged Identity Management (PIM).

Without appropriate access controls, approval processes, and oversight, someone could accidentally deploy an insecure resource. PIM helps organizations manage privileged access by allowing eligible users to activate elevated permissions when needed instead of permanently holding those permissions.


## Findings and recommendations
Implement a deployment review process requiring security approval before production releases.
Use Azure Policy to audit or deny deployments that violate organizational security requirements.
Implement PIM and role-based access control (RBAC) to limit permanent privileged access.


## What I learned
Public exposure: I learned how publicly accessible storage resources can expose information to unauthorized users.
Azure networking: I learned where to find the Function App's public network access settings and why they matter.
Identity management: I learned why application identities and permissions need to be reviewed before deployment.
Least privilege: I learned that resources should only have the access they actually need.
Deployment reviews: I learned that I should compare a new deployment against the existing production configuration before approving it.









