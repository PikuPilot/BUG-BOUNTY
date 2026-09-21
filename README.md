# BUG-BOUNTY
MY BUG BOUNTY WORK SO FAR.....

SUBMITTED 4 REPORTS ON HACKERONE
<img width="1365" height="677" alt="h1 reports submitted" src="https://github.com/user-attachments/assets/575a0b02-75c7-430c-8072-07a899df546e" />

1st REPORT ON DISCOVER VDP

THE REPORT :

aryannaik submitted a report to Discover VDP.
July 22, 2026, 10:07pm UTC
Summary:
The Discover subdomain messaging.discover.com is missing critical security headers that are properly implemented on other Discover properties such as secure.discover.com. This exposes users to clickjacking, MIME-sniffing attacks, and SSL downgrade attacks.
Steps To Reproduce:
Details for how we can reproduce the issue
1.Open terminal and run the following command to check headers on messaging.discover.com:
curl -k -I https://messaging.discover.com
2. Observe that NO security headers are present in the response.
3. For comparison, run the same command on secure.discover.com:
curl -k -I https://secure.discover.com
4. Observe that ALL four security headers are present on secure.discover.com:
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Content-Security-Policy: script-src 'self' 'unsafe-inline' 'unsafe-eval'; object-src 'self'
Supporting Material/References:
Terminal Output - messaging.discover.com (VULNERABLE):
HTTP/1.1 503 Service Unavailable
Pragma: no-cache
Cache-Control: private, max-age=0, no-cache, no-store
Content-Type: text/html
Content-Length: 1
Date: Wed, 22 Jul 2026 21:16:06 GMT
Connection: keep-alive
Set-Cookie: ...
Set-Cookie: ...
text
(Notice: NO security headers present - Strict-Transport-Security, X-Frame-Options, X-Content-Type-Options, Content-Security-Policy are all missing)
Terminal Output - secure.discover.com (SECURE - Comparison):
HTTP/1.1 403 Forbidden
Date: Wed, 22 Jul 2026 21:17:08 GMT
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Content-Security-Policy: script-src 'self' 'unsafe-inline' 'unsafe-eval'; object-src 'self'
text
(ALL 4 security headers are present)
Other affected subdomains identified during testing (partial list):
bank.discover.com
developer.discover.com
apis.discover.com
portal.discover.com
m.discover.com
apps.discover.com
products.discover.com
labs.discover.com
(Multiple other subdomains with missing headers)
Screenshots Attached:
Terminal - messaging.discover.com showing NO security headers
Terminal - secure.discover.com showing ALL 4 security headers
Terminal - Side-by-side comparison
Browser DevTools - messaging.discover.com showing NO headers in Response Headers
Browser DevTools - secure.discover.com showing ALL 4 headers in Response Headers
References:
https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security
https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options
https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options
https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy
Impact
The missing security headers on messaging.discover.com (and numerous other Discover subdomains) expose users to multiple attack vectors:
Clickjacking (UI Redressing) - Missing X-Frame-Options allows attackers to embed the page in an invisible iframe and trick users into performing unintended actions, potentially leading to credential theft or unauthorized actions.
MIME Type Sniffing - Missing X-Content-Type-Options allows browsers to interpret files as a different MIME type, potentially executing malicious code disguised as legitimate content.
SSL/TLS Downgrade Attacks - Missing Strict-Transport-Security (HSTS) allows attackers to force users to use HTTP instead of HTTPS, enabling man-in-the-middle attacks and credential interception.
XSS Protection Bypass - Missing Content-Security-Policy allows attackers to inject malicious scripts more easily as there are no restrictions on allowed content sources, increasing the risk of cross-site scripting attacks.
Business Impact:
Users accessing messaging.discover.com could be compromised through clickjacking or MITM attacks
Potential theft of session cookies, credentials, or other sensitive information
Damage to Discover's reputation and user trust
Increased risk of account takeover and data breaches
Affected Assets:
messaging.discover.com
bank.discover.com
developer.discover.com
apis.discover.com
portal.discover.com
m.discover.com
apps.discover.com
products.discover.com
labs.discover.com
(144 total subdomains identified with missing headers)
Remediation:
Add the following headers to all affected subdomains:
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Content-Security-Policy: script-src 'self' 'unsafe-inline' 'unsafe-eval'; object-src 'self'
Severity Justification: P4 (Low)
While these headers are critical security controls, their absence does not directly lead to compromise but significantly increases risk exposure. The vulnerability is easily exploitable in combination with other issues.
5 attachments

F6302919: realproof1.png
F6302920: realproof2.png
F6302921: realproof3.png
F6302922: realproof4.png
F6302923: realproof5.png

THE RESPONSE :

<img width="1145" height="488" alt="image" src="https://github.com/user-attachments/assets/6a3ac897-5fa3-4ce1-b2b5-d5a79cc8484a" />


2nd REPORT ON PRISM

THE REPORT :

aryannaik submitted a report to PRISM.
August 13, 2026, 9:37am UTC
Summary:
A valid, unrestricted Google Maps JavaScript API Key is exposed in the HTML source code of the public newsletter signup page. This API key is visible to any unauthenticated user who views the page source. An attacker could steal this API key to perform unauthorized access to Google Maps services, resulting in unexpected financial charges to the organization's Google Cloud account via abuse of the Maps API quotas (e.g., mass tile requests, Geocoding API abuse).
Steps To Reproduce:
Navigate to the newsletter signup page: https://www.belvilla.com/service/newsletter-signup
Right-click on the page and select View Page Source (or press Ctrl+U).
Press Ctrl+F to search the page and type: data-google-maps-key.
Observe the exposed API key in the <div id="site-settings"> tag.
Supporting Material/References:
The exact HTML element containing the key:
Code
•
382 Bytes




<div id="site-settings"
     data-platform-id="bvdir"
     data-language-id="en"
     data-domain-id="wwwcom"
     data-page-type="mailing"
     data-lister-uri="/search/"
     data-promo-uri="/newsletter-offer"
     data-device-type="d"
     data-cookie-domain=".belvilla.com"
     data-google-maps-key="AIzaSyC3K7guIyc3F8BAUksU-nV2Zbtk2nIF-JA"
     data-partners-params="">
</div>
[attachment / reference]
Impact
Summary:
Financial Loss: The exposed key can be used by attackers to make unauthorized Google Maps API calls, potentially incurring unexpected costs on the Belvilla Google Cloud billing account.
Bypassing Quotas: Attackers can use this key to bypass standard Google Maps usage limits for their own projects.
Service Disruption: Abusive usage could exhaust Google Maps quota, causing mapping features on the Belvilla website to fail.
While this is an Information Disclosure, the key is unrestricted. An attacker can easily scrape this key, attach it to a proxy tool, and perform millions of Google Maps Geocoding or Tile requests. This poses a direct financial risk to Belvilla's Google Cloud billing account, and a Denial of Service risk to the mapping features on the website if the daily quota is exceeded.
1 attachment

F6457352: keyproof.png

THE RESPONSE :

<img width="1138" height="444" alt="image" src="https://github.com/user-attachments/assets/d1d90f13-d5e9-4e0b-9631-6c8a0a216e47" />


3rd REPORT ON SEMTECH 

THE REPORT :

aryannaik submitted a report to Semtech.
15 days ago
Summary:
The internal Jira Project Management instance used by Semtech is publicly accessible from the internet without any network-level IP restrictions (VPN or allowlist). This exposes the login portal to unauthenticated attackers, allowing them to:
1.Enumerate valid usernames via login timing or password reset flows.
2.Perform credential stuffing and brute-force attacks against corporate accounts.
3.Exploit known vulnerabilities in the specific Atlassian Jira version if it is outdated.
Steps To Reproduce:
1.Navigate to https://jira.semtech.com/login.jsp.
2.Observe that the page returns a 200 OK and displays a valid login form.
3.Note that this internal enterprise tool is accessible without requiring a VPN connection.
Supporting Material/References:
Impact
Summary: Public exposure of an internal Jira instance allows attackers to target the enterprise authentication system with brute-force attacks or exploit known vulnerabilities, potentially leading to unauthorized access to internal project data, source code repositories, and sensitive business information.
2 attachments

F6649853: proof1.jpeg
F6649854: proof2.png

THE RESPONSE :

<img width="1142" height="444" alt="image" src="https://github.com/user-attachments/assets/b149cca9-ead6-46f6-ad22-4341b484f68d" />


4th REPORT ON SEMTECH

THE REPORT :

aryannaik submitted a report to Semtech.
15 days ago
Summary:
The WordPress REST API on m2mconnectivity.com.au is publicly accessible without authentication. By querying the /wp-json/wp/v2/media and /wp-json/wp/v2/comments endpoints, an unauthenticated attacker can retrieve the entire media library (including internal PDFs and documents) and all user comments (including author email addresses and IP addresses). This exposes sensitive business data and user PII to the public internet.
Steps To Reproduce:
1.Navigate to https://www.m2mconnectivity.com.au/wp-json/wp/v2/media?per_page=100.
2.Observe the 200 OK response containing the list of internal media files.
3.Navigate to https://www.m2mconnectivity.com.au/wp-json/wp/v2/comments?per_page=100.
4.Observe the 200 OK response containing author names, emails, and comment content.
Supporting Material/References:
Impact
Summary: Attackers can:
1.Access internal business documents and project files.
2.Harvest user PII (emails, names, IP addresses) for phishing campaigns.
3.Map internal organizational structure and business operations without authentication.
2 attachments

F6650202: proof01.png
F6650203: proof02.png

THE RESPONSE :

<img width="1142" height="447" alt="image" src="https://github.com/user-attachments/assets/bdcba7c4-70a8-414d-b7c0-402af030cd6a" />

