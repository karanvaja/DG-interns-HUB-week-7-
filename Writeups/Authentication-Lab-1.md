# Authentication Lab 1: Username enumeration via different responses

## 1. Lab Name & Difficulty
- **Lab Name:** Username enumeration via different responses
- **Difficulty:** APPRENTICE

## 2. Objective
This lab is vulnerable to username enumeration and password brute-forcing. The goal is to enumerate a valid username, brute-force their password, and access their account page.

## 3. Vulnerability Explanation
The application reveals different error messages depending on whether the username exists or not. 
- If the username is **invalid**, it returns: `Invalid username`
- If the username is **valid but the password is wrong**, it returns: `Incorrect password`

This difference in response allows an attacker to automatically enumerate valid usernames, which significantly reduces the search space for a brute-force attack.

## 4. Steps / Payloads (How to solve using Burp Suite)
1. **Intercept the Login Request:** Open Burp Suite, turn on Intercept, and try logging in with random credentials (e.g., `test:test`). Send the `POST /login` request to **Burp Intruder**.
2. **Enumerate Username:**
   - In Intruder, clear the payload markers and set the payload position on the `username` parameter.
   - Load the provided list of candidate usernames as the payload.
   - Start the attack. Look at the **Length** or **Response** column. Most will say "Invalid username", but one will say "Incorrect password".
   - Note down the valid username (e.g., `albuquerque`).
3. **Brute-force Password:**
   - Go back to the Intruder tab. Change the payload position to the `password` parameter.
   - Set the `username` parameter to the valid one you just found.
   - Load the provided list of passwords as the payload.
   - Start the attack. Look for a response with a different status code (e.g., `302 Found`) or a different length indicating a successful login.
4. **Exploit:** Log in using the discovered username and password.

## 5. Impact
Attackers can discover valid usernames, which is the first step in a targeted brute-force attack. Once a valid username is known, the attacker can focus their efforts on guessing the password, potentially leading to a full account takeover.

## 6. Remediation
- **Generic Error Messages:** Always use identical, generic error messages for failed login attempts (e.g., "Invalid username or password").
- **Rate Limiting:** Implement rate limiting or CAPTCHAs to prevent automated brute-forcing.
- **Account Lockout:** Temporarily lock accounts after multiple failed login attempts.

## 7. Screenshot
*(Insert your screenshot here showing "Congratulations, you solved the lab!" and the account page)*

<img width="1917" height="971" alt="Authentication lab 1" src="https://github.com/user-attachments/assets/2f4dc881-2b8a-406c-ad81-40774282425b" />
<img width="1917" height="1028" alt="sovle lav 1" src="https://github.com/user-attachments/assets/91695d90-5f74-4176-b5e2-bc44c61ac057" />
<img width="1917" height="972" alt="lab1" src="https://github.com/user-attachments/assets/d8f6b33c-0128-4073-a85f-ec5ba42ebc1c" />









