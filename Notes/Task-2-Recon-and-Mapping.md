
## 1. Objective
The objective of this task is to perform reconnaissance on target web applications (OWASP Juice Shop) to build a site map, identify endpoints, parameters, cookies, and determine the technology stack using Burp Suite.

## 2. Target Details
- **Target Application:** OWASP Juice Shop
- **Access URL:** `http://juiceshop.localtest.me:3000` (Used to bypass browser proxy restrictions for localhost)
- **Tool Used:** Burp Suite Community Edition, Firefox (with FoxyProxy)

## 3. Reconnaissance & Mapping Process
1.  **Traffic Generation:** Ensured Burp Suite was running with "Intercept" turned OFF so all traffic would flow to the HTTP History. Navigated through the Juice Shop application (Home page, Product details, Search bar, Login page).
2.  **Site Map Generation:** Navigated to `Target` -> `Site map` in Burp Suite. The application automatically populated the directory structure based on the captured traffic.
3.  **Endpoint & Parameter Discovery:** Analyzed the `Proxy` -> `HTTP history` tab to identify API endpoints and the parameters they accept.
4.  **Technology Fingerprinting:** Analyzed the HTTP Response headers to identify the underlying server and framework.

## 4. Findings

### A. Technology Stack
By inspecting the HTTP response headers, the following technology stack was identified:
- **Server:** The `Server` header indicates the application is hosted on a specific server (e.g., nginx).
- **Framework:** The `X-Powered-By: Express` header confirms the backend is built using **Node.js** and the **Express.js** framework.
- **Frontend:** The application uses Angular (identified by the JavaScript assets loaded).

### B. Cookies Observed
- `language=en`: Used to store the user's language preference.
- `welcomebanner_status=dismiss`: Used to track if the user has dismissed the initial welcome banner.
- *(Upon successful login, a JWT `token` cookie would also be present).*

### C. Identified Endpoints (Minimum 5)
1.  **`GET /`** - The main home page of the application.
2.  **`GET /rest/products/search?q=`** - API endpoint used for searching products.
3.  **`GET /rest/products/{id}/reviews`** - API endpoint to fetch reviews for a specific product.
4.  **`GET /api/Quantities`** - API endpoint to fetch product quantities.
5.  **`GET /rest/user/whoami?fields=email`** - API endpoint to fetch the currently logged-in user's details.
6.  **`GET /assets/public/images/products/basket.jpg`** - Static asset endpoint (images).

### D. Identified Parameters (Minimum 3)
1.  **`q`** (Query parameter): Used in the search endpoint (`/rest/products/search?q=apple`). It takes a string value to search for products.
2.  **`fields`** (Query parameter): Used in the user endpoint (`/rest/user/whoami?fields=email`). It dictates which fields of data should be returned by the API.
3.  **`id`** (Path parameter): Used in the reviews endpoint (`/rest/products/52/reviews`). It specifies the product ID for which reviews are being requested.

## 5. Screenshots
*(Insert your screenshots here)*
- **Screenshot 1:** Burp Suite Target -> Site Map showing the directory structure of Juice Shop.
- <img width="1917" height="1078" alt="Site-Map" src="https://github.com/user-attachments/assets/59bf2a00-d167-4ec9-9372-a4387a6882ea" />


- **Screenshot 2:** Proxy -> HTTP History showing the captured requests (e.g., `/rest/products/search?q=`).
- <img width="955" height="1078" alt="Search-Endpoint-JuiceShop" src="https://github.com/user-attachments/assets/a6221362-2be7-4d44-ac2f-f4f93b49598b" />

- **Screenshot 3:** Request/Response view showing the `X-Powered-By: Express` header for technology fingerprinting.
<img width="955" height="1078" alt="Search-Endpoint-JuiceShop" src="https://github.com/user-attachments/assets/38f45a47-9073-43df-a459-ba31a6805b34" />



## 6. Note on Secondary Target
The secondary target provided in the task, `testphp.vulnweb.com` (and related Acunetix domains), was found to be offline/unreachable during the testing period. Therefore, the reconnaissance and mapping were successfully completed using the locally hosted OWASP Juice Shop instance.
