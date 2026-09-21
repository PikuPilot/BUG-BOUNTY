# BUG-BOUNTY
MY BUG BOUNTY WORK SO FAR.....

SUBMITTED 4 REPORTS ON HACKERONE
<img width="1365" height="677" alt="h1 reports submitted" src="https://github.com/user-attachments/assets/575a0b02-75c7-430c-8072-07a899df546e" />

1st REPORT ON DISCOVER VDP

THE REPORT :

aryannaik submitted a report to Discover VDP.
The Discover subdomain messaging.discover.com is missing critical security headers that are properly implemented on other Discover properties such as secure.discover.com. This exposes users to clickjacking, MIME-sniffing attacks, and SSL downgrade attacks.

THE RESPONSE :

<img width="1145" height="488" alt="image" src="https://github.com/user-attachments/assets/6a3ac897-5fa3-4ce1-b2b5-d5a79cc8484a" />


2nd REPORT ON PRISM

THE REPORT :

aryannaik submitted a report to PRISM.
A valid, unrestricted Google Maps JavaScript API Key is exposed in the HTML source code of the public newsletter signup page. This API key is visible to any unauthenticated user who views the page source. An attacker could steal this API key to perform unauthorized access to Google Maps services, resulting in unexpected financial charges to the organization's Google Cloud account via abuse of the Maps API quotas (e.g., mass tile requests, Geocoding API abuse).


THE RESPONSE :

<img width="1138" height="444" alt="image" src="https://github.com/user-attachments/assets/d1d90f13-d5e9-4e0b-9631-6c8a0a216e47" />


3rd REPORT ON SEMTECH 

THE REPORT :

aryannaik submitted a report to Semtech.
The internal Jira Project Management instance used by Semtech is publicly accessible from the internet without any network-level IP restrictions (VPN or allowlist). This exposes the login portal to unauthenticated attackers, allowing them to:
1.Enumerate valid usernames via login timing or password reset flows.
2.Perform credential stuffing and brute-force attacks against corporate accounts.
3.Exploit known vulnerabilities in the specific Atlassian Jira version if it is outdated.

THE RESPONSE :

<img width="1142" height="444" alt="image" src="https://github.com/user-attachments/assets/b149cca9-ead6-46f6-ad22-4341b484f68d" />


4th REPORT ON SEMTECH

THE REPORT :

aryannaik submitted a report to Semtech.
The WordPress REST API on m2mconnectivity.com.au is publicly accessible without authentication. By querying the /wp-json/wp/v2/media and /wp-json/wp/v2/comments endpoints, an unauthenticated attacker can retrieve the entire media library (including internal PDFs and documents) and all user comments (including author email addresses and IP addresses). This exposes sensitive business data and user PII to the public internet.

THE RESPONSE :

<img width="1142" height="447" alt="image" src="https://github.com/user-attachments/assets/bdcba7c4-70a8-414d-b7c0-402af030cd6a" />

