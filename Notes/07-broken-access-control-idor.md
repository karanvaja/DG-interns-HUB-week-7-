# 7. Broken Access Control and IDOR

---

## 🔹 What is Broken Access Control?

- **Broken Access Control (BAC)** occurs when an application lets a user **do, see, or change something they should not**.
- It is the **#1 risk** in the OWASP Top 10 (A01:2021).
- **Authentication** asks *"who are you?"* — **Authorization** asks *"what are you allowed to do?"*.
- BAC is an **authorization** failure, not an authentication failure.

**Common subtypes:**

| Subtype | Description |
|---|---|
| **IDOR / BOLA** | Accessing another user's object by changing an identifier (horizontal escalation) |
| **BFLA** | Reaching admin-level functions as a regular user (vertical escalation) |
| **Forced Browsing** | Accessing hidden/unlinked endpoints directly |
| **Mass Assignment** | Modifying fields (e.g., `role`) that should not be user-controllable |

---

## 🔹 What is IDOR?

- **IDOR = Insecure Direct Object Reference** — the app uses a user-controlled identifier (e.g., `id=123`) to access an object **without checking ownership**.
- The attacker changes the ID to access **another user's data**.
- It is a **horizontal privilege escalation** — same role, different user.

**Example:**

     Legitimate: GET /api/user?id=1001 (User A's own data)
     Attacker: GET /api/user?id=1002 (User B's data — if returned, IDOR!)

---

## 🔹 How to Test: Changing IDs

**The Two-Account Method (critical for valid findings):**
- Hold **two low-privilege accounts** — Alice (A) and Bob (B) — and one admin (Carol) for vertical tests.
- Authenticate as **A**, then replay A's session against **B's object**. If A receives B's data, the ownership check is missing.
- **Confirm A can still reach A's own object** in the same run — so a refusal is a real denial, not an expired session.

**Where identifiers appear:**

| Location | Example |
|---|---|
| **Path** | `/users/1002/profile`, `/orders/57` |
| **Query string** | `?id=1002`, `?account=57`, `?file=x` |
| **Body / JSON** | `{"orderId": 1002}`, hidden form fields |
| **Headers / Cookies** | `X-Account-Id`, tenant cookies, trusted claims |

**Steps:**
1. Walk the app as **Account A** with Burp recording — inventory every request carrying an object identifier.
2. Send the request to **Repeater** and swap A's session cookie for B's object ID.
3. **Compare responses** — if A receives B's data with `200`, that is IDOR.
4. **Verify ownership, not just authentication:** a logged-in caller reaching another owner's object is the signal.
5. Test **non-sequential references** too — UUIDs, slugs, and filenames still leak in listings and error messages.

**⚠️ Warning:** An identifier you can change proves nothing on its own. **Only a second account receiving the first account's data** is the finding.

---

## 🔹 How to Test: Changing Roles (Vertical Privilege Escalation / BFLA)

- The missing check is **role** — an ordinary caller reaches a higher-privileged function.
- **Test approach:**
  - Call **admin/hidden endpoints** with a **normal user session** or token.
  - Try **alternate HTTP methods** on the same path (e.g., `DELETE /api/users/456` as a normal user) — should be `403`, may be `200`.
  - Enumerate admin endpoints (`/api/v1/admin/users`) and attempt access.
- **Mass assignment angle:** Try adding fields to a normal update request:
  ```json
  PATCH /api/v1/users/me
  {"name": "Alice", "role": "admin", "verified": true}

If the server applies these fields, that is BOPLA (Broken Object Property Level Authorization).

## 🔹 How to Test: Changing HTTP Methods

| **Test** | **Purpose** |
|---|---|
| `GET` → `POST` / `PUT` / `DELETE` / `PATCH` | Find methods that bypass authorization checks. |
| Verb Tampering | Check whether filters only validate `GET` requests but allow other HTTP methods. |
| `X-HTTP-Method-Override` Header | Check whether frameworks allow overriding the HTTP method using this header. |
| `OPTIONS` Request | Identify allowed HTTP methods on an endpoint and map the attack surface. |

- REST APIs often expose HTTP methods not intended for regular users.
- During authorized VAPT testing, test all relevant HTTP methods on every endpoint.

🔹 Mapping to MITRE ATT&CK T1078 (Valid Accounts)
 What T1078 is:

- Adversaries obtain and abuse credentials of existing accounts to gain Initial Access, Persistence, Privilege Escalation, or Defense Evasion.

- Compromised credentials may bypass access controls and grant persistent access to remote systems.

- Adversaries may choose not to use malware — using only legitimate access makes them harder to detect.

## 🔹 How Broken Access Control / IDOR Relates to T1078

| **Connection** | **Explanation** |
|---|---|
| **Privilege Escalation** | IDOR allows a low-privileged user to access other users' data horizontally by using their own valid account. |
| **Defense Evasion** | All traffic is authenticated and appears legitimate. There may be no malware or exploit signature. |
| **Valid Accounts Abuse** | The attacker uses their own valid low-privileged account to access resources they are not authorized to access. |
| **No Vulnerability Needed** | Like T1078, IDOR exploitation may require no complex exploit — just a missing authorization check and a modified resource ID. |

### 🔹 T1078 – Core Challenge

Because the login is genuine, attacker activity can look like normal user behavior.

**Detection requires:** Behavioral analysis rather than relying only on signature-based detection.

## 🔹 Detection Opportunities

Because T1078 and Broken Access Control (BAC) abuse use **legitimate authentication mechanisms**, detection depends on identifying **unusual user behavior** rather than only malicious activity.

### 📊 Detection Signals Table

| **Signal** | **What to Look For** |
|---|---|
| **Sequential ID Enumeration** | One session requesting a sequence of object identifiers it has never accessed before. |
| **Cross-User Object Access** | An account accessing objects across a wide range of user identifiers. |
| **403/404 Spikes Followed by 200s** | Repeated access denials followed by successful responses, indicating possible probing. |
| **Role-vs-Endpoint Mismatch** | A non-admin user requesting admin-only endpoints. |
| **High Per-Session Object Diversity** | A legitimate user accesses a few of their own objects, while an attacker may access hundreds of other users' objects. |
| **Auth-Swap Flip** | A `403` response followed within seconds by a `200` response on the same path but with a different Authorization header. Possible token switching or unauthorized access. |
| **Path-ID vs Actor-UID Mismatch** | The URL contains a user ID (`/users/<id>/...`) that does not match the authenticated user's UID, indicating possible horizontal privilege escalation. |

### 🔹 Key Detection Strategy

- Monitor unusual access patterns.
- Correlate authentication logs with API access logs.
- Track user IDs and resource ownership.
- Alert on repeated authorization failures followed by successful access.
- Investigate unusual changes in Authorization headers.

**SOC Analyst Tip:** Focus on *who accessed what, when, and whether they were authorized to access it.*

### 🔍 Where to Look (Log Sources)

| **Source** | **What It Reveals** |
|---|---|
| **Web Access Logs** | Object IDs requested per session and HTTP status code patterns. |
| **Application Authorization Logs** | Every authorization failure, including caller, object, and reason. A burst of denials across multiple objects may indicate suspicious activity. |
| **Identity Provider (IdP) Logs** | Impossible travel, risky sign-ins, and repeated MFA failures. |
| **WAF / Rate Limiting** | Rapid sequential ID requests and unusual enumeration speed. |

🛡️ Detection Rules (Examples)
- IDOR pattern: Alert when a user's session requests object IDs that do not belong to them (path ID ≠ actor UID).

- Auth-swap: Alert when a 4XX on a (IP, path) pair is followed by a 2XX on the same pair with a different Authorization header within a short window.

- Enumeration: Alert when one session touches hundreds of distinct identifiers or steps through a numeric sequence.

⚠️ What Reduces Evidence
- An attacker who reads slowly, stays within plausible ID ranges, and uses a valid session looks almost exactly like a user.

- This is why detection keyed on per-session object diversity and role-vs-endpoint mismatches survives what request-content filtering misses — the requests are individually unremarkable, and only their distribution gives them away.

🔹 Remediation
- Server-side authorization on every request — never trust client-supplied IDs.

- Indirect object references — map user → object (e.g., session-based mapping).

- Deny-by-default — explicitly grant access, not explicitly deny.

- Validate role claims server-side — never trust role from the client.

- Whitelist updatable fields — prevent mass assignment.

- Audit and log all authorization decisions.


## 📊 Quick Summary Table

| **Aspect** | **Key Point** |
|---|---|
| **Core Flaw** | The server processes a user-controlled identifier without checking resource ownership. |
| **Test Method** | Use two authorized test accounts (A and B). Send Account A's session with Account B's object ID. If B's data is returned, it indicates an IDOR vulnerability. |
| **IDs** | Check identifiers in paths, query parameters, request bodies, headers, and cookies. Change one at a time. |
| **Roles** | Test normal user sessions against admin-only endpoints. |
| **Methods** | Test `GET` / `POST` / `PUT` / `DELETE` / `PATCH` on relevant endpoints. |
| **T1078 Link** | Abuse of valid accounts to access unauthorized resources without requiring malware. |
| **Detection** | Monitor sequential IDs, cross-user access, 403 → 200 response patterns, and role mismatches. |
| **Key Insight** | The pattern of access is the signal, not individual requests. |
| **Remediation** | Implement server-side authorization, use indirect object references where appropriate, and follow a deny-by-default approach. |

