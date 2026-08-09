Privacy Policy — API Interceptor
Effective Date: August 9, 2026 | Last Updated: August 9, 2026

Product: API Interceptor by Pristine (Chrome Extension)

Publisher: Pristine Internet Services

Website: pristineinternet.in

1. Overview
API Interceptor by Pristine is a Chrome browser extension that helps developers capture, inspect, and debug API calls (XHR and Fetch requests) in real time. This privacy policy explains what data the extension accesses, how it is used, and your rights regarding that data.

2. Data Collection Summary
Data Type	Collected?	Stored Where	Transmitted Externally?
API request/response data	Yes (locally only)	Browser memory & session storage	No
User preferences (theme, settings)	Yes	Chrome extension storage	No
Anonymous usage analytics	Yes (opt-out available)	Google Analytics (GA4)	Yes (anonymized)
Personal information (name, email, etc.)	No	N/A	No
Browsing history	No	N/A	No
Passwords or authentication tokens	No	N/A	No
3. How the Extension Works
API Interceptor by Pristine injects a script into web pages you visit to intercept XMLHttpRequest (XHR) and Fetch API calls made by that page. This interception happens entirely within your browser. The intercepted data (URLs, headers, request bodies, response bodies, and timing information) is displayed in the extension's DevTools panel or side panel for your inspection.

4. Data That Stays Local
The following data is processed entirely within your browser and never leaves your device:

Intercepted API request URLs, methods, headers, and bodies
API response status codes, headers, and bodies
Click-to-API correlation data
Saved/bookmarked requests
cURL command history
Exported JSON files (saved to your local filesystem)
This data is stored temporarily in browser memory and Chrome's session storage during your browsing session. It is automatically cleared when you close the tab or browser. Saved requests persist in Chrome's local extension storage until you manually delete them.

5. Anonymous Usage Analytics
To help us improve the extension, we collect anonymous, non-personally-identifiable usage data via Google Analytics 4 (Measurement Protocol). This includes:

Extension install and update events
Panel open events (DevTools vs. Side Panel)
Theme changes (light/dark/system)
Feature usage counts (e.g., click inspector toggled, requests cleared)
We do NOT collect:

URLs you visit
Content of any API requests or responses
Any personally identifiable information
IP addresses (Google Analytics is configured without IP collection)
Opt-Out of Analytics
You can opt out of anonymous analytics at any time:

Open the extension
Go to Settings (gear icon)
Toggle off "Anonymous Usage Analytics"
6. Permissions Explained
Permission	Why It's Needed
storage	Saves your preferences (theme, settings) and temporarily buffers intercepted requests
scripting	Injects the interceptor script into pages to capture API calls
activeTab	Accesses the current tab to inject the interceptor
tabs	Tracks per-tab request counts for the badge counter
sidePanel	Provides the side panel UI for viewing intercepted requests
host_permissions (<all_urls>)	Allows the extension to work on any website you choose to debug
7. Third-Party Services
The extension uses the following third-party service:

Google Analytics 4 (Measurement Protocol) — for anonymous usage analytics only. Google's privacy policy: policies.google.com/privacy
8. Data Security
All intercepted API data remains within your browser's sandboxed extension environment. We do not operate any servers that receive, store, or process your data. The extension does not communicate with any Pristine Internet Services servers.

9. Children's Privacy
This extension is a developer tool and is not directed at children under 13. We do not knowingly collect data from children.

10. Changes to This Policy
We may update this privacy policy from time to time. Changes will be reflected on this page with an updated "Last Updated" date. Continued use of the extension after changes constitutes acceptance of the revised policy.

11. Contact Us
If you have questions about this privacy policy or the extension's data practices, contact us at:

Email: contact@pristineinternet.in
Website: pristineinternet.in
This privacy policy applies exclusively to the "API Interceptor by Pristine" Chrome extension published by Pristine Internet Services.
