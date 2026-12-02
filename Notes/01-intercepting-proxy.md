# 1. Intercepting Proxy, HTTPS Interception & Browser Setup

---

## 🔹 How an Intercepting Proxy Works

An intercepting proxy sits **between the browser and the target server**. Every HTTP(S) request
and response passes through it, allowing the tester to **pause, inspect, modify, forward, or drop**
traffic before it reaches its destination.

**Traffic flow:**
     Browser ──► Intercepting Proxy (Burp) ──► Target Server
     Browser ◄── Intercepting Proxy (Burp) ◄── Target Server


**What the proxy can do:**

- **Intercept** — pause a request/response mid-flight.
- **Inspect** — view headers, cookies, body, and parameters.
- **Modify** — change values (e.g., `role=user` → `role=admin`).
- **Forward / Drop** — send onward or discard.
- **Log** — keep a history of all traffic for later review.

---

## 🔹 How HTTPS Interception Uses the Burp CA Certificate

HTTPS traffic is encrypted with **TLS** end-to-end. By default the proxy only sees ciphertext.
To read it, Burp performs a **Man-in-the-Middle (MITM)** using its own **CA certificate**.

**Step-by-step:**

1. Burp generates its **own CA certificate** (and a unique **leaf certificate per host**,
   signed by that CA).
2. The browser connects to Burp thinking it is the real server.
3. Burp presents a **forged certificate for the target site**, signed by the **Burp CA**.
4. If the browser **trusts the Burp CA**, it accepts the forged certificate.
5. Burp **decrypts** the request, shows it to you, then **re-encrypts** it to the real server.
6. The response is decrypted, shown, and re-encrypted back to the browser.

**Key prerequisite:**

- Import **`cacert.der`** (Burp's CA certificate) into the **browser / OS trust store**
  (or use a dedicated testing browser profile).
- Without trusting the CA → you get **TLS/certificate warnings** and no decryption.

> 💡 Use a **separate browser profile** for testing so your personal traffic isn't intercepted.

---

## 🔹 Pointing a Browser at `127.0.0.1:8080`

**Steps:**

1. In Burp: **Proxy → Options → Proxy Listeners** → ensure a listener is bound to
   `127.0.0.1` on port `8080`.
2. In the browser: set **HTTP Proxy** and **HTTPS Proxy** to:
   - **Host:** `127.0.0.1`
   - **Port:** `8080`
3. Install/trust the **Burp CA certificate** (`cacert.der`) in the browser.
4. Browse the target — requests now appear in **Burp → Proxy → HTTP history**.

**Best practices:**

- Bind the listener to **`127.0.0.1` only** (loopback) — safer than `0.0.0.0`.
- Use **Burp's built-in browser** or a **separate profile**.
- Exclude sensitive personal sites from interception.

---

## 📊 Quick Reference Table

| Concept | Detail |
|---|---|
| **Proxy role** | Sits between browser and server; inspect/modify/drop traffic |
| **HTTPS decryption** | MITM using Burp's generated CA + per-host leaf certs |
| **Trust requirement** | Import `cacert.der` into browser/OS trust store |
| **Listener address** | `127.0.0.1:8080` (loopback only) |
| **Browser config** | HTTP + HTTPS proxy → `127.0.0.1:8080` |
| **Safety** | Separate profile, loopback binding, in-scope targets only |
