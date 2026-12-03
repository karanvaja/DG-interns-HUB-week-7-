
# Access Control Lab 1: Unprotected admin functionality

## 1. Lab Name & Difficulty
- **Lab Name:** Unprotected admin functionality
- **Difficulty:** APPRENTICE

## 2. Objective
This lab has an unprotected admin panel. The goal is to solve the lab by finding the admin panel and using it to delete the user `carlos`.

## 3. Vulnerability Explanation
The vulnerability here is a **Vertical Privilege Escalation** due to security through obscurity. The developers have hidden the admin panel but failed to implement proper access control mechanisms (like authentication or authorization checks). Because the panel is unauthenticated, any regular user who discovers the URL can access administrative functions. 

## 4. Steps / Payloads (How to solve)
1. **Reconnaissance:** Navigate to the lab home page. Since there are no visible links to the admin panel, we need to look at the underlying code.
2. **Find the hidden path:** View the page source (Right-click -> View Page Source) or use Burp Suite to intercept the response.
3. **Analyze Source Code:** Looking at the source code, we find a JavaScript block that reveals the admin panel URL.
   - *Screenshot reference:* `var isAdmin = false; if (isAdmin) { ... adminPanelTag.setAttribute('href', '/admin-zsq76u'); ... }`
4. **Access the Panel:** Copy the hidden URL path (`/admin-zsq76u`) and append it to the lab's base URL.
5. **Exploit:** Navigate to `https://[lab-id].web-security-academy.net/admin-zsq76u`.
6. **Action:** In the admin panel, locate the user `carlos` and click the **Delete** button.
7. **Result:** The user is deleted, and the lab is solved.

## 5. Impact
If an attacker discovers the hidden admin URL, they gain full administrative access to the application. This allows them to view, modify, or delete sensitive data, create rogue admin accounts, or compromise the entire system. Security through obscurity is not a valid defense.

## 6. Remediation
- **Implement Proper Authorization:** Do not rely on hiding URLs. The server must verify if the user making the request has the necessary privileges (e.g., `isAdmin = true`) before processing any administrative action.
- **Role-Based Access Control (RBAC):** Implement strict RBAC to ensure that only authenticated and authorized users can access specific endpoints.

## 7. Screenshot
*(Insert your screenshot here showing "Congratulations, you solved the lab!" and "User deleted successfully!")*

<img width="1917" height="1032" alt="01 lab" src="https://github.com/user-attachments/assets/3ae07357-1f34-43f3-95cf-f9f5031d0641" />

<img width="1917" height="1032" alt="1 lab" src="https://github.com/user-attachments/assets/b60ce740-a90c-46f6-bdc5-bebde6116dc2" />
