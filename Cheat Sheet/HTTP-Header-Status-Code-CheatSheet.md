# HTTP Header / Status Code - Security Meaning - What to Test

| HTTP Header / Status Code | Security Meaning | What to Test |
| :--- | :--- | :--- |
| **200 OK** | The request succeeded. | Check if sensitive data (like API keys, tokens, PII) is exposed in the response body. |
| **301 / 302 Redirect** | The resource has moved permanently or temporarily. | Test for **Open Redirect** vulnerabilities by manipulating the `Location` header. |
| **401 Unauthorized** | Authentication is required and has failed or has not yet been provided. | Test for weak credentials, username enumeration (different error messages), or bypassing auth. |
| **403 Forbidden** | The server understood the request but refuses to authorize it. | Attempt to bypass access controls (e.g., adding `X-Forwarded-For: 127.0.0.1` or changing HTTP methods). |
| **500 Internal Server Error** | The server encountered an unexpected condition. | Test for **SQL Injection**, **Command Injection**, or malformed inputs causing crashes (look for verbose error messages). |
| **Set-Cookie** | Instructs the browser to store a cookie. | Check if the `HttpOnly` and `Secure` flags are missing. Check if `SameSite` is set to `None` without `Secure`. |
| **Server** | Identifies the web server software (e.g., Apache, Nginx). | Check for known vulnerabilities (CVEs) associated with that specific server version. |
| **X-Powered-By** | Identifies the backend framework (e.g., PHP, Express). | Look up known exploits or default configurations for that specific technology stack. |
| **Location** | Used in redirects to specify the new URL. | Test for **Open Redirects** by injecting external domains (e.g., `Location: http://evil.com`). |
| **Access-Control-Allow-Origin** | Defines which origins can access the resource (CORS policy). | Check if it reflects arbitrary origins (e.g., `Origin: http://evil.com`). Look for `*` on sensitive endpoints. |
| **Content-Security-Policy (CSP)** | Defines approved sources of content to prevent XSS. | Check if CSP is missing or if it uses `unsafe-inline` or `unsafe-eval`, which can be bypassed. |
| **Strict-Transport-Security (HSTS)** | Forces the browser to use HTTPS only. | Check if it's missing. If missing, test for SSL Stripping attacks (Man-in-the-Middle). |
| **X-Frame-Options** | Protects against Clickjacking attacks. | Check if it's missing or set to `ALLOW-FROM`. Try to load the site in an `<iframe>` to test. |
| **X-Content-Type-Options** | Prevents MIME-sniffing vulnerabilities. | If missing, try uploading a file with a mismatched extension (e.g., an HTML file with a `.jpg` extension). |
| **Authorization: Bearer** | Used to pass JWTs or OAuth tokens. | Test for broken JWT implementations (e.g., changing `alg` to `none` or weak secret keys). |
| **Referer** | Shows the URL from which the request originated. | Test if the server relies on the `Referer` header for access control (it can be easily spoofed). |