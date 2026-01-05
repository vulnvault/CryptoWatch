# 🕵️‍♂️ Lab Walkthrough: CryptoWatch (SSRF)

**Difficulty:** Medium
**Category:** Web Exploitation / SSRF
**Objective:** Breach the perimeter, pivot to the internal network via SSRF, and exfiltrate administrative keys.

---

### 📝 Phase 1: Initial Access

**Goal:** Gain authenticated access to the dashboard.

1. **Reconnaissance:**
Upon navigating to the application (Port `8000`), we are presented with a login screen. We have no credentials. Standard procedure dictates enumerating the web server for hidden files or configuration errors.
2. **Checking `robots.txt`:**
A common place for developers to hide sensitive paths is the `robots.txt` file.
* **URL:** `http://<VM_IP>:8000/robots.txt`
* **Result:**
```text
User-agent: *
Disallow: /dev/app_config.json

```




3. **Retrieving Credentials:**
The robots file reveals a "dev" configuration file.
* **URL:** `http://<VM_IP>:8000/dev/app_config.json`
* **Response:**
```json
{
    "app_name": "CryptoWatch Pro",
    "default_creds": {
        "user": "vulnos@vos.local",
        "pass": "********",
        "role": "admin"
    }
}

```




```


```


4. **Login:**
Use the credentials found in the config file to log in.
* **Flag 1 (Password):** `********` (Submit the password found in the JSON)



---

### 🔓 Phase 2: Vulnerability Identification

**Goal:** Identify the SSRF vector.

1. **Explore the Application:**
Navigate through the dashboard tabs. The **"Import Tools"** tab (`/import`) is particularly interesting. It asks for a URL to "Fetch external market data."
2. **Test the Input:**
Enter a benign external URL to see how the server behaves.
* **Input:** `https://www.google.com`
* **Observation:** The application connects to Google, retrieves the content, and displays the **Status Code**, **Headers**, and **Body**.
* **Diagnosis:** The server is fetching resources on our behalf. This is a classic **Server-Side Request Forgery (SSRF)** vulnerability.



---

### 🛠 Phase 3: Internal Discovery (SSRF)

**Goal:** Scan the localhost network to find hidden services.

1. **The Concept:**
Since the server fetches whatever URL we give it, we can ask it to fetch resources from *itself* (localhost). This allows us to bypass firewall rules that block outside access to internal ports.
2. **Port Scanning via SSRF:**
We need to guess which port the internal service is running on. Common internal ports include 8080, 3000, 5000, 9000.
* **Payload 1:** `http://127.0.0.1:80` (Connection Refused)
* **Payload 2:** `http://127.0.0.1:8080`


3. **The Hit:**
When submitting `http://127.0.0.1:8080`, the server responds with a `200 OK`.
Look at the **Headers** section in the output console:
```json
"X-Service-Banner": "VulnOS{REDACTED_FLAG}"

```


* **Flag 2:** `VulnOS{REDACTED_FLAG}`



---

### 💸 Phase 4: Data Exfiltration (API Fuzzing)

**Goal:** Retrieve the private keys from the hidden internal service.

1. **The Obstacle:**
We have established that the internal service exists at `http://127.0.0.1:8080`. However, accessing the root (`/`) only returns a generic banner. To find the sensitive data, we must identify the correct API endpoint.
2. **Fuzzing Strategy:**
Since we cannot browse the internal site directly, we must "blind fuzz" the path. We can use **Burp Suite Intruder** or a custom script to send requests to the "Import" tool, changing the internal URL path each time.
* **Target:** `http://localhost:8000/import`
* **Payload (POST Body):** `url=http://127.0.0.1:8080/FUZZ`


3. **Common API Wordlists:**
We target common internal naming conventions.
* `/admin`
* `/config`
* `/api/v1/status`
* `/keys`
* `/wallet`
* `/api/admin/keys`


4. **Execution & Discovery:**
Upon sending these requests, most return `404 Not Found`. However, the path **/api/admin/keys** returns a `200 OK` with a JSON body.
5. **The Final Payload:**
Submit the following URL into the Import Tool:
```text
http://127.0.0.1:8080/api/admin/keys

```


6. **Result:**
The application fetches the internal JSON data and displays it:
```json
{
    "status": "success",
    "wallet_id": "0x3f5ce59235b3b38c",
    "private_key": "VulnOS{REDACTED_FLAG}",
    "access_level": "ROOT"
}

```


* **Flag 3:** `VulnOS{REDACTED_FLAG}`
