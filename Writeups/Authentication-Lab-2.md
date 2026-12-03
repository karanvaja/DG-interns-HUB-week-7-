# Authentication Lab 2: 2FA simple bypass

## 1. Lab Name & Difficulty
- **Lab Name:** 2FA simple bypass
- **Difficulty:** APPRENTICE

## 2. Objective
This lab's two-factor authentication can be bypassed. You have already obtained a valid username and password, but do not have access to the 2FA verification code. The goal is to access Carlos's account page.

## 3. Vulnerability Explanation
The application fails to properly enforce the 2FA step on the server side. After a user enters their correct username and password, the application sets a session cookie to indicate a partial login (e.g., `verify=user`). However, the application does not check if the `verify` state was actually completed before granting access to the authenticated pages (like `/my-account`).

## 4. Steps / Payloads (How to solve using Burp Suite)
1. **Login as Wiener:** Log in with the credentials `wiener:peter`.
2. **Intercept the 2FA Request:** When prompted for the 2FA code, open Burp Suite and intercept the traffic. 
3. **Analyze Session State:** Notice the request URL is `/login2` and there is a session cookie set. Instead of entering the code, look at the address bar. It shows you are on `/login2`.
4. **Bypass the Check:** Try to directly access the account page by modifying the URL in your browser to `/my-account`. (Or intercept the `GET /login2` request and change the path to `GET /my-account`).
5. **Exploit (Login as Carlos):** 
   - Log out of Wiener's account.
   - Log in with Carlos's credentials: `carlos:montoya`.
   - When the 2FA prompt appears (URL is `/login2`), do not enter a code. Instead, simply change the URL in your browser's address bar to `https://[lab-id].web-security-academy.net/my-account`.
6. **Result:** You will be logged directly into Carlos's account, and the lab will be solved.

## 5. Impact
Bypassing 2FA allows an attacker to completely compromise an account if they have obtained the user's password (e.g., via phishing or a data breach). This defeats the purpose of having a second layer of security.

## 6. Remediation
- **Strict Server-Side State Management:** The server must track the login state. Do not issue a full session cookie until both factors (password AND 2FA code) have been successfully validated.
- **Force Redirects:** If a user attempts to access an authenticated page while in the `login2` (pending) state, the server should immediately redirect them back to the 2FA page.
- **Secure Session Flags:** Ensure session cookies are properly scoped and cannot be manipulated to skip authentication steps.

## 7. Screenshot
*(Insert your screenshot here showing "Congratulations, you solved the lab!" while logged in as Carlos)*


<img width="1916" height="1031" alt="lab 2 2fa sovle" src="https://github.com/user-attachments/assets/266de735-acb8-4775-b3af-db058494b881" />
<img width="1917" height="1032" alt="lab 2 fa login" src="https://github.com/user-attachments/assets/f83ece19-70aa-4711-ade1-79036f6b0848" />
<img width="1917" height="1038" alt="lab2  2fa" src="https://github.com/user-attachments/assets/5f9dc7d0-0bba-41c7-babb-4b0d7ab04daa" />
<img width="1917" height="1032" alt="2fa baypass" src="https://github.com/user-attachments/assets/b99bad90-5dc5-4db2-be6d-075d6302feed" />




















