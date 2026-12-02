# 8. Anatomy of a Professional Finding

---

## 🔹 What is a Professional Finding?

- A **finding** is a documented security issue discovered during testing.
- A **professional finding** is one that a developer can **understand, reproduce, and fix** without asking you questions.
- It must be **clear, specific, reproducible, and actionable**.
- Every finding follows a **consistent structure** so reports are easy to read and compare.

---

## 🔹 Anatomy of a Finding — Required Fields

| # | Field | Purpose |
|---|---|---|
| 1 | **Title** | Concise, specific name of the issue |
| 2 | **Severity & CVSS** | How bad it is, with a standardized score |
| 3 | **Affected URL & Parameter** | Exact location of the flaw |
| 4 | **Description** | What the flaw is and why it is wrong |
| 5 | **Proof-of-Concept (PoC) Steps** | Numbered steps to reproduce |
| 6 | **Evidence** | Screenshots, HTTP requests/responses, logs |
| 7 | **Impact** | Business/technical consequence |
| 8 | **Remediation** | How to fix it |
| 9 | **References** | Standards, CVEs, docs |

---

## 🔹 1. Title

- **Concise and specific** — says exactly what and where.
- Format: **[Vulnerability Type] in [Endpoint/Feature] Allows [Impact]**
- ❌ Bad: "Security issue found"
- ✅ Good: "IDOR in `/api/user/{id}` Allows Access to Other Users' Data"

---

## 🔹 2. Severity & CVSS

- **Severity rating:** Critical / High / Medium / Low / Informational
- **CVSS v3.1** provides a **standardized numeric score (0.0–10.0)** + vector string.
- **CVSS Base Metrics:**

| Metric | Meaning | Example Values |
|---|---|---|
| **AV** (Attack Vector) | How it is exploited | Network (N), Adjacent (A), Local (L) |
| **AC** (Attack Complexity) | Difficulty | Low (L), High (H) |
| **PR** (Privileges Required) | Auth needed | None (N), Low (L), High (H) |
| **UI** (User Interaction) | Victim action needed | None (N), Required (R) |
| **S** (Scope) | Affects other components | Unchanged (U), Changed (C) |
| **C** (Confidentiality) | Data exposure | None (N), Low (L), High (H) |
| **I** (Integrity) | Data modification | None (N), Low (L), High (H) |
| **A** (Availability) | Service disruption | None (N), Low (L), High (H) |

**Example:**
    CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N → Score: 7.5 (High)
- **AV:N** = remotely exploitable
- **PR:L** = needs a low-priv account
- **C:H** = high confidentiality impact (data leak)

---

## 🔹 3. Affected URL & Parameter

- **Exact endpoint** — full URL and HTTP method.
- **Exact parameter** — which input is vulnerable.
- **Example:**
-   GET https://target.com/api/user/123
    Parameter: id (path parameter)

---

## 🔹 4. Description

- **What the flaw is** — in plain language.
- **Why it is wrong** — the security principle violated.
- **Where it occurs** — component/feature.
- Keep it **short and factual** — no fluff.

**Example:**
> The `/api/user/{id}` endpoint returns any user's profile data when the `id` path parameter is changed. The server does not verify that the authenticated user owns the requested object, allowing any logged-in user to read other users' PII.

---

## 🔹 5. Proof-of-Concept (PoC) Steps

- **Numbered, reproducible steps** anyone can follow.
- Include **exact requests** and **expected vs actual** results.
- **Example:**
-  Log in as User A (id=1001).
- Send: GET /api/user/1001 → returns User A's data (expected).
- Send: GET /api/user/1002 → returns User B's data (unexpected!).
- Observe: 200 OK with User B's name, email, phone.


---

## 🔹 6. Evidence

- **Screenshots** of the request/response.
- **Raw HTTP requests/responses** (from Burp).
- **Logs** or timestamps.
- **Must prove the finding** — not just describe it.
- Redact sensitive data where needed, but keep enough to prove the issue.

---

## 🔹 7. Impact

- **Business consequence:** data breach, privacy violation, financial loss, account takeover, compliance failure (GDPR, etc.).
- **Technical consequence:** unauthorized access, data modification, privilege escalation.
- **Who is affected:** users, admins, the organization.
- **Example:**
> An attacker can enumerate and download PII (names, emails, phone numbers) of all users, leading to a privacy breach and potential regulatory penalties under GDPR.

---

## 🔹 8. Remediation

- **Specific, actionable fix guidance.**
- **Example:**
- Enforce **server-side authorization** — verify the authenticated user owns the requested object.
- Use **indirect object references** (map user → object instead of raw IDs).
- Add **automated authorization tests** to the CI pipeline.

---

## 🔹 9. References

- **OWASP** (Top 10, Cheat Sheets)
- **CWE** (Common Weakness Enumeration)
- **MITRE ATT&CK** (if applicable)
- **Vendor documentation** / RFCs
- **Example:**
- OWASP Top 10 A01:2021 — Broken Access Control
- CWE-639 — Authorization Bypass Through User-Controlled Key
- MITRE ATT&CK T1078 — Valid Accounts

---

## 🔹 Full Finding Template (Copy-Paste)

```markdown
## Finding: [Title]

| Field | Value |
|---|---|
| **Severity** | [Critical / High / Medium / Low / Info] |
| **CVSS v3.1** | [Vector String] — [Score] ([Rating]) |
| **Affected URL** | [Full URL + HTTP method] |
| **Affected Parameter** | [Parameter name + location] |

### Description
[What the flaw is, why it is wrong, where it occurs.]

### Proof of Concept
1. [Step 1]
2. [Step 2]
3. [Step 3]
4. [Expected vs Actual result]

### Evidence
- [Screenshot / HTTP request / response / logs]

### Impact
[Business and technical consequence.]

### Remediation
- [Fix 1]
- [Fix 2]

### References
- [OWASP / CWE / MITRE / Vendor docs]

## 📊 Quick Summary Table

| **Field** | **Key Question It Answers** |
|---|---|
| **Title** | What is the issue? |
| **Severity & CVSS** | How serious is the vulnerability? |
| **Affected URL & Parameter** | Where is the vulnerability located? |
| **Description** | What is wrong and why is it a security issue? |
| **PoC Steps** | How can I reproduce the vulnerability? |
| **Evidence** | What proof confirms the vulnerability? |
| **Impact** | Why does this vulnerability matter? |
| **Remediation** | How can the vulnerability be fixed? |
| **References** | Where can I find more information? |


  
