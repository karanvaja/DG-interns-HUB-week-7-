# 4. Recon and Mapping

---

## 🔹 What is Recon and Mapping?

- **Recon (Reconnaissance):** The process of gathering information about a target **before** attacking it.
- **Mapping:** Building a structured picture of the target's **attack surface** — hosts, paths, parameters, technologies, and auth requirements.
- **Goal:** Understand what exists, what is exposed, and where to test — **without** (ideally) alerting the target.
- Good recon = **better testing** and **fewer blind spots**.

---

## 🔹 Passive vs Active Recon

| Aspect | Passive Recon | Active Recon |
|---|---|---|
| **Touches target directly?** | ❌ No direct interaction | ✅ Sends requests to the target |
| **Detection risk** | Very low / none | Detectable — can trigger WAF/alerts |
| **Examples** | OSINT, Google dorking, Shodan, WHOIS, certificate transparency, Wayback Machine, public repos | Crawling, directory brute-force, parameter fuzzing, port scans, subdomain enumeration |
| **Data source** | Third-party / public sources | Live target responses |
| **Goal** | Build a picture **quietly** | **Confirm** and **enumerate** live attack surface |
| **Tools** | Google, Shodan, crt.sh, WHOIS, theHarvester, Wayback | Burp Spider, ffuf, gobuster, nmap, dirsearch |

- **Best practice:** Start **passive** (quiet, low-risk), then move to **active** (confirm findings).
- Passive recon **never** sends traffic to the target — it relies on data already public.

---

## 🔹 Key Recon Artifacts

### 🤖 `robots.txt`
- A file at the **root** (`/robots.txt`) that tells crawlers which paths **not** to index.
- **Security relevance:**
  - Often **leaks sensitive paths** (e.g., `/admin`, `/backup`, `/internal`).
  - Attackers read it as a **roadmap** of interesting directories.
  - ⚠️ **Never assume it is enforced** — it is advisory only.

### 🗺️ `sitemap.xml`
- Lists the site's **URLs and structure** for search engines.
- **Security relevance:**
  - Reveals **hidden / forgotten pages** (old admin panels, staging links).
  - Shows the **full URL hierarchy** → helps map parameters and endpoints.
  - Often includes **last-modified dates** → hints at active/abandoned areas.

### 📜 JavaScript Files
- JS often contains **hardcoded logic, endpoints, and secrets**.
- **What to mine:**
  - **API endpoints** (`/api/v1/...`, GraphQL paths).
  - **Hidden parameters** and feature flags.
  - **Secrets** (API keys, tokens, internal URLs) — accidentally left in code.
  - **Client-side validation** logic (which can be bypassed).
- **Tools:** LinkFinder, JS beautifiers, browser DevTools → Sources tab.

### 🔧 Parameters & Hidden Fields
- **Where to find them:**
  - Query strings (`?id=123&role=user`).
  - Form bodies (`POST` data).
  - **Hidden form fields** (`<input type="hidden">`).
  - JSON request bodies and response objects.
  - JavaScript variables and config objects.
- **Why they matter:**
  - Hidden fields often carry **`role`, `price`, `user_id`, `isAdmin`** → prime for **tampering** (mass assignment / IDOR).
  - Unvalidated parameters are common **injection** points.
- **Tip:** Always test parameters that are **hidden** — developers assume users won't see them, but Burp does.

---

## 🔹 Recon Workflow (Summary)

1. **Passive:** WHOIS, DNS, certificate transparency, Shodan, Google dorks, Wayback.
2. **Read** `robots.txt` and `sitemap.xml` for path hints.
3. **Crawl** the site (Burp Spider / manual browsing) to build a site map.
4. **Mine JavaScript** for endpoints, parameters, and secrets.
5. **Extract parameters** (visible + hidden) from forms, URLs, and JS.
6. **Active:** confirm live endpoints with directory/parameter discovery (see next note).
7. **Document** everything: hosts → paths → parameters → auth level → notes.

---

## 📊 Quick Summary Table

| Artifact | What It Is | Security Value |
|---|---|---|
| **Passive recon** | Public data only | Low-noise attack-surface picture |
| **Active recon** | Direct requests to target | Confirms live endpoints (detectable) |
| **robots.txt** | Crawler exclusion file | Leaks sensitive paths |
| **sitemap.xml** | URL index for crawlers | Reveals hidden/forgotten pages |
| **JavaScript files** | Client-side code | Endpoints, params, secrets |
| **Parameters / hidden fields** | Inputs & state values | Tampering, IDOR, injection points |
