
# File Path Traversal Lab 1: File path traversal, simple case

## 1. Lab Name & Difficulty
- **Lab Name:** File path traversal, simple case
- **Difficulty:** APPRENTICE

## 2. Objective
This lab contains a path traversal vulnerability in the display of product images. The goal is to retrieve the contents of the `/etc/passwd` file.

## 3. Vulnerability Explanation
The application uses user-supplied input to construct a file path when loading product images (e.g., `filename=51.jpg`). It fails to sanitize or validate the input to prevent directory traversal sequences (like `../`). This allows an attacker to traverse out of the intended web root directory and read arbitrary files on the server's filesystem.

## 4. Steps / Payloads (How to solve using Burp Suite)
1. **Intercept Request:** Open Burp Suite, turn on Intercept, and click on a product to view its details. Look for the request fetching the product image: `GET /image?filename=51.jpg HTTP/2`.
2. **Send to Repeater:** Right-click the request and select **Send to Repeater**.
3. **Modify Payload:** In the Repeater tab, locate the `filename` parameter. To traverse up to the root directory and read the passwd file, change the value to:
   `filename=../../../etc/passwd`
4. **Send Request:** Click **Send**. 
5. **Analyze Response:** In the Response tab, you will see the contents of the `/etc/passwd` file (e.g., `root:x:0:0:root:/root:/bin/bash...`). 
6. **Result:** The server returns the file contents, and the lab is solved.

## 5. Impact
An attacker can read sensitive files on the server, such as configuration files (containing database credentials), source code, or system files like `/etc/passwd`. In severe cases, it can lead to Remote Code Execution (RCE) if the attacker can access SSH keys or write files.

## 6. Remediation
- **Avoid Direct File Paths:** Do not pass user-supplied filenames directly to the filesystem API.
- **Use Indirection:** Use an index or map valid filenames to internal files (e.g., user inputs "1" and the app loads "image1.jpg").
- **Sanitize Input:** Strip path traversal sequences (`../`, `..\`) and use functions like `basename()` to ensure the input is just a filename.
- **Chroot/Jail:** Run the web server in a restricted environment where it cannot access critical system files.

## 7. Screenshot
*(Insert your screenshot here showing the successful retrieval of /etc/passwd in Burp Repeater and the "Congratulations, you solved the lab!" banner)*


<img width="1917" height="1037" alt="path traversal " src="https://github.com/user-attachments/assets/7aff9293-309e-4311-b587-2a2e53346336" />
<img width="1912" height="1078" alt="image intercept " src="https://github.com/user-attachments/assets/da778f0f-4bde-45df-a981-74a14c294d17" />
<img width="1917" height="1037" alt="file path lab 1" src="https://github.com/user-attachments/assets/3a2aace8-b535-4f3d-907a-505d3d44abae" />
<img width="1917" height="1078" alt="change filename " src="https://github.com/user-attachments/assets/02b1df1b-382b-426a-8295-97cc4e86e11b" />
<img width="1917" height="1042" alt="1 lab file path " src="https://github.com/user-attachments/assets/ef7d9d6d-392c-4645-95dc-88143025a2fd" />






















