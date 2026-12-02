# 6. Burp Intruder Attack Types

---

## 🔹 What is Burp Intruder?

- An **automated attack tool** in Burp Suite that sends **many requests** with **payloads** inserted into defined positions.
- Used for **brute-force, fuzzing, and enumeration**.
- You define:
  - **Payload positions** — where the payloads go (e.g., `§username§`, `§password§`).
  - **Payload sets** — the values to insert (wordlists, numbers, etc.).
  - **Attack type** — how payloads are combined across positions.

> ⚠️ **Community Edition:** Intruder is **throttled** (rate-limited) — slow for large attacks.

---

## 🔹 Attack Types Overview

| Attack Type | Payload Sets | Positions Filled | Behavior | Example |
|---|---|---|---|---|
| **Sniper** | **One** | **One at a time** | Iterates each payload through each position individually | Fuzz a single `id=` parameter |
| **Battering ram** | **One** | **All at once** | Same payload inserted into **every** position simultaneously | `username=X&password=X` |
| **Pitchfork** | **Multiple** | **One per position** | Each set advances **in parallel (lock-step)** | Paired `user1:pass1`, `user2:pass2` |
| **Cluster bomb** | **Multiple** | **One per position** | **Every combination** (cartesian product) | Username list × Password list |

---

## 🔹 1. Sniper

- **One payload set**, inserted into **one position at a time** (other positions stay at their base value).
- Cycles through **each position separately**.
- **Best for:** testing a **single parameter** or small number of positions.

**Example:**

  Request: GET /api/user?id=§1§&name=§john§
Payloads: 1, 2, 3, 4, 5

Burp sends:
id=1&name=john
id=2&name=john ← payloads move through position 1
id=3&name=john
...
id=1&name=1 ← then position 2
id=1&name=2
...

- **Use case:** IDOR testing — fuzz a single `id=` parameter with a list of IDs (1–1000).

---

## 🔹 2. Battering Ram

- **One payload set**, inserted into **ALL positions at the same time**.
- The **same payload value** goes everywhere.
- **Best for:** when the **same value** is needed in multiple positions.

**Example:**

Request: POST /login username=§admin§&password=§admin§
Payloads: admin, test, root

Burp sends:
username=admin&password=admin
username=test&password=test
username=root&password=root

- **Use case:** testing `username=X&password=X` (same value in both fields).

---

## 🔹 3. Pitchfork

- **Multiple payload sets** (one per position), advanced **in parallel — lock-step**.
- Set 1 value #1 pairs with Set 2 value #1, then #2 with #2, etc.
- **Best for:** **paired / matched** data (1:1 correspondence).

**Example:**

Positions: username=§u§&password=§p§
Set 1 (users): admin, alice, bob
Set 2 (passwords): pass1, pass2, pass3

Burp sends:
username=admin&password=pass1
username=alice&password=pass2
username=bob&password=pass3

- **Use case:** known credential pairs (user1:pass1, user2:pass2) — not brute-force, **matched lists**.

---

## 🔹 4. Cluster Bomb

- **Multiple payload sets**, and Burp tries **every combination** of payloads (cartesian product).
- Set 1 value #1 × all of Set 2, then Set 1 #2 × all of Set 2, etc.
- **Best for:** **brute-force combinations** where you don't know the pairing.

**Example:**

Positions: username=§u§&password=§p§
Set 1 (users): admin, alice
Set 2 (passwords): pass1, pass2, pass3

Burp sends:
admin:pass1
admin:pass2
admin:pass3
alice:pass1
alice:pass2
alice:pass3



- **Use case:** username list × password list = classic **credential brute-force matrix**.

---

## 📊 Comparison Summary

| Feature | Sniper | Battering ram | Pitchfork | Cluster bomb |
|---|---|---|---|---|
| **Payload sets** | 1 | 1 | Multiple (1 per pos) | Multiple (1 per pos) |
| **Positions** | One at a time | All at once (same value) | One per position (paired) | All combinations |
| **Total requests** | Payloads × positions | Payloads | Longest set length | Set1 × Set2 × ... |
| **Best for** | Single-param fuzzing | Same value everywhere | Matched pairs | Brute-force combos |
| **Example** | Fuzz one `id=` | `user=X&pass=X` | `user1:pass1` | Users × Passwords |

---

## ⚠️ Community Edition Note

- Intruder is **throttled** in Community Edition — attacks run **slow**.
- Professional Edition removes the throttle for **fast** attacks.
- For large brute-force in Community, consider **ffuf** or **hydra** as alternatives.




