# OS Command Injection Lab 1: OS command injection, simple case

## 1. Lab Name & Difficulty
- **Lab Name:** OS command injection, simple case
- **Difficulty:** APPRENTICE

## 2. Objective
This lab contains an OS command injection vulnerability in the product stock checker. The goal is to execute the `whoami` command to determine the name of the current user.

## 3. Vulnerability Explanation
The application passes user-supplied data (product ID and store ID) directly into a shell command executed on the server. Because it doesn't sanitize the input, an attacker can use shell metacharacters (like `;`, `&`, `|`) to break out of the intended command and execute arbitrary system commands.

## 4. Steps / Payloads (How to solve using Burp Suite)
1. **Intercept Request:** On a product page, scroll down to the stock checker, select a store, and click "Check stock". Intercept this request in Burp Suite.
2. **Send to Repeater:** Send the `POST /product/stock` request to the **Repeater** tab.
3. **Analyze Request:** The body of the request looks like this: `productId=1&storeId=1`.
4. **Modify Payload:** Inject a command separator (`|` or `;`) followed by the `whoami` command into the `storeId` parameter. 
   *Payload:* `productId=1&storeId=1|whoami`
5. **Send Request:** Click **Send**.
6. **Analyze Response:** In the response, you will see the output of the stock checker, followed by the output of the `whoami` command (e.g., `peter` or `www-data`).
   *(Note: Using the pipe `|` character is highly effective here as it tells the shell to execute the next command regardless of the first one's success).*
7. **Result:** The current user is revealed, and the lab is solved.

## 5. Impact
OS Command Injection is a critical vulnerability. It allows attackers to execute arbitrary commands on the server, potentially leading to full system compromise, data theft, installation of malware, or using the server as a pivot point to attack internal networks.

## 6. Remediation
- **Avoid Shell Execution:** Do not call shell commands with user input. Use built-in language APIs or libraries to achieve the same functionality.
- **Input Validation:** Strictly validate user input (e.g., ensure `storeId` is a number).
- **Escaping:** If shell execution is unavoidable, escape shell metacharacters carefully.
- **Least Privilege:** Run the web server process with the lowest possible privileges (never as root).

## 7. Screenshot
*(Insert your screenshot here showing the successful execution of whoami in Burp Repeater/Proxy and the "Congratulations, you solved the lab!" banner)*


<img width="1917" height="977" alt="sovle" src="https://github.com/user-attachments/assets/5f205da2-151e-46e1-9201-3d37aae89678" />
<img width="1917" height="1027" alt="os lab 1" src="https://github.com/user-attachments/assets/f747c37f-6384-4b01-9c65-fc4d32d2870a" />
<img width="1917" height="1032" alt="os command 1" src="https://github.com/user-attachments/assets/7c7d3ddc-b880-478e-a863-baf57713fb65" />




























