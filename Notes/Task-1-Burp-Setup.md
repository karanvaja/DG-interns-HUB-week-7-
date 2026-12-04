# Task 1: Setup and Interception

## 1. Setup Steps
- Installed Burp Suite Community Edition.
- Configured FoxyProxy in the browser to route traffic through `127.0.0.1:8080`.
- Ensured Burp Suite Proxy Listener is running on port 8000.

## 2. CA Certificate Installation Process
To intercept HTTPS traffic without browser warnings, I installed the Burp CA certificate:
1. Exported the certificate from Burp (Proxy -> Options -> Import/export CA certificate -> DER format).
2. Imported the `.cer` file into the browser's Certificate Manager.
3. Enabled "Trust this certificate for identifying websites".

## 3. DVWA Login Interception
- Target: Metasploitable 2 (IP: 127.0.0.1)
- URL: `http://127.0.0.1/dvwa/`
- Set Burp Intercept to "ON".
- Entered credentials (admin/password) and clicked Login.
- Captured the `POST /dvwa/login.php` request in Burp Suite.

**Captured Request Details:**
- **Method:** POST
- **Parameters:** `username=admin`, `password=password`, `Login=Login`
- **Cookies:** `PHPSESSID=...`

## 4. Screenshots
- (Screenshot 1: Burp Proxy tab showing Intercept is ON and the POST request)
- <img width="955" height="926" alt="Proxy-Intercept-Login" src="https://github.com/user-attachments/assets/0568c53c-73ea-457f-a7cd-a125786bad57" />

- (Screenshot 2: HTTP History tab showing the intercepted request)
- <img width="1272" height="928" alt="HTTP-History-DVWA" src="https://github.com/user-attachments/assets/dfcfff8d-9943-4e30-b65a-bfa83ab5029a" />
