# 5. Directory and Endpoint Discovery

---

## 🔹 What is Directory & Endpoint Discovery?

- The process of finding **hidden files, directories, and endpoints** on a web server that are not linked in the visible site.
- Also called **content discovery**, **forced browsing**, or **directory brute-forcing**.
- Uses a **wordlist** of common names and appends each one to a base URL to check if it exists.

---

## 🔹 How Wordlists Work

- A **wordlist** is a plain-text file with candidate names, one per line (e.g., `admin`, `backup.zip`, `api/v1`, `config.php`).
- The tool **appends each entry** to the base URL and sends a request.
- The response is judged by **status code, response size, or content**:

| Response | Interpretation |
|---|---|
| **200 OK** | Resource exists |
| **301 / 302** | Redirect — often a directory exists |
| **403 Forbidden** | Exists but access denied — still interesting! |
| **401 Unauthorized** | Exists but requires auth |
| **404 Not Found** | Does not exist |
| **500** | Exists but errors — worth investigating |

- **Filtering** is key — tools let you hide noise (e.g., hide all 404s or responses of a known size).

### 📚 SecLists
- The **standard curated wordlist collection** for security testing.
- Community-maintained, organized by **use case**:
  - `Discovery/Web-Content/` — directories & files
  - `Discovery/DNS/` — subdomains
  - `Fuzzing/` — parameters, payloads
  - `Passwords/` — credential lists
  - `Usernames/`, `Payloads/`, etc.
- Why it's preferred: **well-organized, actively maintained, covers many scenarios**, and is the de-facto reference in the community.

---

## 🔹 ffuf vs gobuster vs dirsearch

| Tool | Language | Strengths | Best For |
|---|---|---|---|
| **ffuf** | Go | Extremely fast, highly flexible, powerful filtering, fuzzes **any position** (paths, params, vhosts, headers) | Modern go-to tool; versatile discovery & fuzzing |
| **gobuster** | Go | Simple, fast, single-purpose (dir/DNS/vhost modes), easy to use | Quick, straightforward directory/DNS brute-force |
| **dirsearch** | Python | User-friendly, recursive by default, good defaults, colorful output | Beginners; recursive enumeration with minimal setup |

- All three perform **the same core job** — appending wordlist entries to URLs.
- **Choose by workflow:**
  - Need **speed + flexibility** → **ffuf**
  - Need **simple & fast** → **gobuster**
  - Need **easy recursive scanning** → **dirsearch**
- **ffuf** is the most versatile because it can fuzz **any part** of a request, not just the path.

---

## 🔹 Why Rate-Limit Scans

- **Avoid DoS (Denial of Service):** High request volume can **take down fragile services** or overload shared infrastructure.
- **Avoid detection & blocking:** WAFs/IPS may **ban your IP**, causing false negatives and skewed results.
- **Accuracy & reproducibility:** A controlled pace gives **reliable, repeatable** results.
- **Ethics & scope:** Respect the **engagement rules**, server load, and **off-peak** testing windows.
- **Professionalism:** A good tester **doesn't break the target** while testing it.

### 🛠️ How to rate-limit
- Use tool flags: `-rate`, `-t` (threads), `--delay`, `-p` (delay between requests in ffuf).
- Reduce thread count for sensitive targets.
- Test during **off-peak hours** and monitor server response times.

---

## 📊 Quick Summary Table

| Topic | Key Point |
|---|---|
| **Wordlist** | List of candidate names appended to URL; judged by status/size |
| **SecLists** | Standard curated wordlist collection by use case |
| **ffuf** | Fast, flexible, fuzz any position — modern go-to |
| **gobuster** | Simple & fast — quick dir/DNS brute-force |
| **dirsearch** | Python, recursive, user-friendly — good for beginners |
| **Rate limiting** | Avoid DoS, detection, and IP bans; ensure accuracy & ethics |
