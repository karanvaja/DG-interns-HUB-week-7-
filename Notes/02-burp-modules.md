# 2. Burp Suite Modules

---

## 🔹 Module Overview Table

| Module | Purpose | One Example Use |
|---|---|---|
| **Proxy** | Intercept, inspect, and modify HTTP(S) traffic in real time | Pause a login request and change `role=user` to `role=admin` |
| **Target** | Site map, scope control, and issue listing | Add `*.target.com` to scope so only in-scope hosts are recorded |
| **Repeater** | Manually resend and tweak a single request repeatedly | Test IDOR by incrementing an `id=` parameter and comparing responses |
| **Intruder** | Automated, parameterized request fuzzing | Brute-force a login with a username/password wordlist |
| **Decoder** | Encode/decode/hash data (URL, Base64, hex, HTML) | Decode a JWT payload or Base64 cookie to read its contents |
| **Comparer** | Diff two requests or responses | Compare a 200 vs 403 response body to spot what changed |
| **Sequencer** | Analyze randomness/entropy of tokens | Check whether session or CSRF tokens are predictable |
| **Logger** | Record all traffic history (newer Burp) | Review past requests to find a parameter you missed |

---

## 🔹 Module Details (Short Notes)

### 🟢 Proxy
- The core of Burp — every request/response flows through it.
- Use **Intercept on/off**, **HTTP history**, and **WebSockets history**.
- Modify requests on the fly before forwarding.

### 🟢 Target
- Builds a **site map** of everything visited.
- **Scope control** keeps testing focused and avoids out-of-scope noise.
- Shows issues (in Pro) grouped by host/path.

### 🟢 Repeater
- Send a request manually, edit it, resend — as many times as needed.
- Ideal for **precise, one-off tests** (IDOR, auth bypass, header tampering).
- Supports multiple tabs to compare variants.

### 🟢 Intruder
- Automates requests with **payload positions**.
- Attack types: **Sniper, Battering ram, Pitchfork, Cluster bomb**.
- Used for brute-force, fuzzing, and parameter enumeration.

### 🟢 Decoder
- Convert between **URL, Base64, hex, HTML, ASCII** and more.
- Hash data (MD5, SHA) for quick checks.
- Useful for reading JWTs, cookies, and encoded parameters.

### 🟢 Comparer
- **Diff** two requests/responses side by side.
- Highlights differences in bytes/words.
- Helps spot subtle changes (e.g., hidden fields, error text).

### 🟢 Sequencer
- Analyzes **entropy/randomness** of tokens.
- Detects predictable session IDs or CSRF tokens.
- Reports statistical quality of samples.

### 🟢 Logger
- Captures a **full history** of traffic (requests + responses).
- Search and filter past traffic.
- Useful when you forgot to save a request in Repeater.

---

## ⚠️ Community Edition Limits

| Feature | Community Limit |
|---|---|
| **Intruder** | **Throttled** (rate-limited) — slow brute-force |
| **Scanner** | **Not available** — no automated vulnerability scanning |
| **Discover Content** | **Not available** — no content discovery feature |
| **Repeater / Proxy / Decoder / Comparer** | **Available** — manual testing works fine |
| **Sequencer** | Available (basic) |
| **Extensions (BApp Store)** | Limited in Community |

> 💡 **Community is fine for manual testing.** Professional unlocks speed + automation (Scanner, fast Intruder, Discover Content).

---

## 📊 Quick Summary Table

| Module | Automation? | Community Available? |
|---|---|---|
| Proxy | Manual | ✅ Yes |
| Target | Manual | ✅ Yes |
| Repeater | Manual | ✅ Yes |
| Intruder | Automated | ⚠️ Throttled |
| Decoder | Manual | ✅ Yes |
| Comparer | Manual | ✅ Yes |
| Sequencer | Semi-auto | ✅ Yes (basic) |
| Logger | Manual | ✅ Yes |
| Scanner | Automated | ❌ No (Pro only) |
| Discover Content | Automated | ❌ No (Pro only) |
