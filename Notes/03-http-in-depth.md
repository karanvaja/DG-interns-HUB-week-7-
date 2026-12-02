# 3. HTTP in Depth

---

## 🔹 HTTP Methods

| Method | Meaning | Security Note |
|---|---|---|
| **GET** | Retrieve a resource | Should be safe/idempotent — no state changes; params leak in logs |
| **POST** | Submit data / create a resource | Body not cached; common target for injection & CSRF |
| **PUT** | Replace a resource entirely | If unprotected → unauthorized overwrite (broken access control) |
| **PATCH** | Partially update a resource | Mass assignment risk if fields not whitelisted |
| **DELETE** | Remove a resource | Missing authz = destructive IDOR |
| **HEAD** | Same as GET but headers only | Can bypass body-based filters; info leak via headers |
| **OPTIONS** | List allowed methods / CORS preflight | Misconfigured CORS often revealed here |
| **TRACE** | Echoes the request back | Should be disabled — can enable XST (Cross-Site Tracing) |

- **Safe methods:** GET, HEAD, OPTIONS, TRACE (should not change state).
- **Idempotent methods:** GET, HEAD, PUT, DELETE (repeating gives same result).
- **Verb tampering:** Try alternate methods — a `403` on GET may allow PUT/DELETE.

---

## 🔹 Key HTTP Headers

| Header | Purpose | Security Relevance |
|---|---|---|
| **Host** | Target hostname | Host header injection can poison caches / reset links |
| **Authorization** | Credentials (Bearer, Basic) | Token leakage, weak schemes |
| **Cookie** / **Set-Cookie** | Session state | See cookie attributes below |
| **Content-Type** | Body format | Mismatch can bypass filters (e.g., JSON vs form) |
| **Content-Length** | Body size | Request smuggling vectors |
| **Location** | Redirect target | Open redirect if user-controlled |
| **Referer** | Originating page | Leaks info; used in some CSRF checks |
| **Origin** | Cross-origin source | Core to CORS enforcement |
| **User-Agent** | Client identifier | Spoofable; sometimes used for filtering |
| **X-Forwarded-For** | Client IP via proxy | Spoofable — IP-based auth bypass |
| **Content-Security-Policy** | Restricts resource loading | Mitigates XSS |
| **Strict-Transport-Security** | Forces HTTPS | Prevents downgrade attacks |
| **X-Frame-Options** | Clickjacking protection | Blocks framing |

---

## 🔹 Cookies & Their Attributes

| Attribute | Meaning | Security Implication |
|---|---|---|
| **HttpOnly** | Not accessible to JavaScript | Mitigates **XSS cookie theft** |
| **Secure** | Sent only over HTTPS | Prevents cleartext leakage / MITM |
| **SameSite=Strict** | Never sent on cross-site requests | Strong **CSRF** protection |
| **SameSite=Lax** | Sent on top-level cross-site GET | Partial CSRF protection (default in modern browsers) |
| **SameSite=None** | Sent on all cross-site requests | **Requires `Secure`**; enables cross-site → CSRF risk if misused |
| **Domain** | Which hosts receive the cookie | Over-broad scope widens attack surface |
| **Path** | URL path scope | Too broad = exposed on more endpoints |
| **Expires / Max-Age** | Lifetime | Long-lived session = bigger theft window |

- **Best practice:** `HttpOnly; Secure; SameSite=Lax` (or `Strict` for sensitive cookies).
- **Session fixation:** ensure a new session ID is issued on login.

---

## 🔹 CORS (Cross-Origin Resource Sharing)

- Controls whether a **browser** allows a page from origin A to read responses from origin B.
- Governed by response headers:
  - `Access-Control-Allow-Origin` (ACAO)
  - `Access-Control-Allow-Credentials`
  - `Access-Control-Allow-Methods` / `-Headers`
- **Dangerous misconfigurations:**
  - Reflecting **arbitrary `Origin`** in ACAO.
  - `ACAO: *` **combined with** `Allow-Credentials: true` (browsers block this, but weak reflection still works).
  - Trusting `null` origin → sandboxed iframe / local file attacks.
- **Impact:** cross-origin data theft (read victim's authenticated data).

---

## 🔹 Content Types

| Content-Type | Use | Security Note |
|---|---|---|
| `application/json` | API data | Parser confusion / JSON injection |
| `application/x-www-form-urlencoded` | Classic form posts | CSRF-prone |
| `multipart/form-data` | File uploads | Malicious file upload, path traversal |
| `text/html` | Web pages | XSS if reflected/unsanitized |
| `text/plain` | Plain text | Often bypasses filters |
| `application/xml` | XML data | XXE (XML External Entity) |
| `application/octet-stream` | Binary | Upload bypass tricks |

- **Mismatch attacks:** server trusts `Content-Type` differently from the client → filter bypass.
- Always **validate on the server**, never trust the client-declared type.

---

## 🔹 Status Codes & Security Implications (10+)

| Code | Meaning | Security Implication |
|---|---|---|
| **200** | OK | Baseline; inspect body for sensitive data leakage |
| **201** | Created | Confirms resource creation (e.g., mass-assignment success) |
| **301 / 302** | Redirect | Open redirect if `Location` is user-controlled |
| **400** | Bad Request | Input validation feedback; useful for fuzzing |
| **401** | Unauthorized | Auth required — test for missing/weak authentication |
| **403** | Forbidden | Authz enforced — try bypass via method/header/path tricks |
| **404** | Not Found | Enumeration signal; **soft-404s** mislead discovery |
| **405** | Method Not Allowed | Test alternate HTTP methods (verb tampering) |
| **429** | Too Many Requests | Rate limiting present — respect it, note it |
| **500** | Server Error | Injection / error leakage; verbose errors reveal internals |
| **502 / 503** | Bad Gateway / Unavailable | Backend instability; sometimes bypasses WAF |
| **200 on unauth request** | — | ⚠️ Possible **broken access control** |

- **Key takeaway:** status codes tell you **how the server responds** — 403s can often be bypassed, 500s can leak internals, and unexpected 200s on unauthenticated requests often signal access-control flaws.

---

## 📊 Quick Summary Table

| Area | Key Security Point |
|---|---|
| **Methods** | Test verb tampering; ensure authz on PUT/DELETE |
| **Headers** | Watch for open redirect, host injection, IP spoofing |
| **Cookies** | Use `HttpOnly` + `Secure` + `SameSite` |
| **CORS** | Avoid reflecting arbitrary Origin with credentials |
| **Content-Type** | Validate server-side; watch for parser mismatches |
| **Status codes** | 403/500/200 anomalies are testing signals |
