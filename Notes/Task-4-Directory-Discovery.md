# Task 4: Directory and Endpoint Discovery

## 1. Objective
To discover hidden directories and endpoints using `ffuf` with a wordlist, and compare the results with the Burp Suite site map to identify unlinked paths.

## 2. Tools and Wordlist
- **Tool:** ffuf (Fast web fuzzer)
- **Wordlist:** `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt`
- **Targets:** 
  - DVWA (`http://127.0.0.1/DVWA/`)
  - OWASP Juice Shop (`http://127.0.0.1:4000/`)

## 3. Commands Used & Analysis

### A. DVWA Directory Discovery
**Command:**
```bash
 ffuf -u http://127.0.0.1/DVWA/FUZZ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -H "Cookie: PHPSESSID=2d078b48d57c0501e5df61b805f124; security=low" -mc 200 -fs 6411
```

### Analysis:
The scan completed successfully (220560 requests) but returned 0 results.
Reason: DVWA is configured to redirect all invalid paths back to the index.php page (returning HTTP 200 OK with a size of 6411 bytes). The filter -fs 6411 successfully removed these false positives. This indicates that DVWA does not have any easily discoverable hidden directories exposed via this wordlist.

### B. Juice Shop Directory Discovery
Command: 
```bash 
 ffuf -u http://127.0.0.1:4000/FUZZ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -mc 200,301,302,403
```

### Analysis:
Juice Shop is a Single Page Application (SPA) and returns a 200 OK status for almost all paths (even invalid ones) to handle client-side routing.
This resulted in many false positives with a consistent response size of 9984 bytes.

Refined Command (used to filter false positives): 
```bash
   ffuf -u http://127.0.0.1:4000/FUZZ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -mc 200,301,302,403 -fs 9984
```

## 4. Discovered Endpoints (Juice Shop)
By analyzing the refined ffuf results and manually verifying in the browser, the following hidden/unlinked endpoints were discovered:

/ftp (Status: 200) - A hidden directory containing backup files (e.g., package.json.bak, coupons.md).
/api (Status: 200) - API directory structure.
/rest (Status: 200) - REST API endpoints.
/assets (Status: 200) - Static assets directory.


## 5. Comparison with Burp Site Map
Burp Site Map: Only contained paths that were manually visited or linked in the UI (e.g., /rest/products/search?q=, /api/Products).

ffuf: Successfully discovered /ftp and other directories that were not linked anywhere in the application's user interface. This highlights the importance of directory brute-forcing during the reconnaissance phase.

## 6. Impact
Hidden directories (like /ftp) may contain sensitive files, backup data, or configuration files that are not intended for public access. Attackers can use these findings to gather sensitive information and plan further attacks.

## 7. Remediation
Remove unnecessary files, backup folders, and hidden directories from production servers.
Configure the web server to return a proper 404 Not Found status code for non-existent pages, rather than redirecting to the homepage or returning a 200 OK.
Implement proper access controls (401/403) for sensitive paths.

## 8. Screenshots
(Ensure these are saved in Findings/ folder)
ffuf-DVWA-NoResults.png (Shows the DVWA scan with size filter)
 <img width="1145" height="550" alt="ffuf-DVWA-NoResults" src="https://github.com/user-attachments/assets/2e508c7f-17f8-443d-bd8a-e7c6ff9035fc" />
ffuf-JuiceShop-Final.png (Shows the Juice Shop scan and results)
<img width="1078" height="598" alt="ffuf-JuiceShop-Final" src="https://github.com/user-attachments/assets/d0972b25-27eb-4f71-97fd-fdbba1f5bb54" />


