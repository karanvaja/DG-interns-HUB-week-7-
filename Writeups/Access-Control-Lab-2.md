# Access Control Lab 2: Unprotected admin functionality with unpredictable URL

## 1. Lab Name & Difficulty
- **Lab Name:** Unprotected admin functionality with unpredictable URL
- **Difficulty:** APPRENTICE

## 2. Objective
This lab has an unprotected admin panel located at an unpredictable URL, but the location is disclosed somewhere in the application. The goal is to access the admin panel and delete the user `carlos`.

## 3. Vulnerability Explanation
Similar to the previous lab, this is a **Vertical Privilege Escalation**. The application uses an unpredictable string in the URL for the admin panel (Security through Obscurity). However, the application mistakenly exposes this URL in the client-side code (JavaScript). Because there are no server-side checks to verify if the user is an admin, knowing the URL is enough to access it.

## 4. Steps / Payloads (How to solve)
1. **Reconnaissance:** Load the lab home page and open the browser's Developer Tools or view the page source.
2. **Analyze Client-Side Code:** Inspect the source code. You will find a script that dynamically builds the navigation links based on user roles.
3. **Extract the URL:** Within the script, look for the hardcoded admin path.
   - *Example:* `if (isAdmin) { ... adminPanelTag.setAttribute('href', '/admin-xyz123'); ... }`
   *(Note: The random string will be different for your specific lab instance).*
4. **Access the Panel:** Copy the extracted path (e.g., `/admin-xyz123`) and paste it into your browser's address bar, appending it to the lab URL.
5. **Exploit:** You now have access to the admin panel. Scroll to find the user `carlos`.
6. **Action:** Click the **Delete** button next to `carlos`.
7. **Result:** The user is removed, and the lab is marked as solved.

## 5. Impact
An attacker with basic web development knowledge can easily inspect client-side code to find hidden endpoints. Once found, unauthorized access allows the attacker to perform destructive actions, such as deleting legitimate users, modifying system configurations, or viewing sensitive information.

## 6. Remediation
- **Server-Side Checks:** All administrative endpoints must have robust server-side authorization checks. The server should never rely on the client to tell it whether a user is an admin.
- **Remove Sensitive Data from Client-Side Code:** Never expose administrative URLs or sensitive logic in client-side JavaScript. If a user is not an admin, the code for the admin panel should not be sent to their browser at all.

## 7. Screenshot
*(Insert your screenshot here showing "Congratulations, you solved the lab!" at the `/admin-zsq76u` or similar URL)*
<img width="1917" height="1028" alt="022 lab" src="https://github.com/user-attachments/assets/38405c8a-a39e-4468-98e1-7a7183139cda" />
<img width="1917" height="1038" alt="020 lab" src="https://github.com/user-attachments/assets/e133883c-9a26-49ea-a8ee-4da08f4d0269" />
<img width="1917" height="1042" alt="lab 2" src="https://github.com/user-attachments/assets/807eec4e-95c9-4f27-95f8-a9cbfddf0f1a" />








