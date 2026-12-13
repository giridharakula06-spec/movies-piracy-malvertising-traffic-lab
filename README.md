# Movies + Cybersecurity — Piracy Streaming & Malvertising Traffic Lab

> **Role Focus:** Non-Coding SOC / Network Traffic & Threat Intelligence Analysis  
> **Safety Methodology:** Zero live malware execution; all web inspection performed via remote cloud browser sandbox (`urlscan.io`) and local baseline packet inspection (`Wireshark`).

---

## 1. Objective & SOC Relevance
Free/pirated movie streaming websites frequently rely on third-party advertising networks, pop-under trackers, and click-triggered redirects to monetize traffic—creating a real-world initial access vector for **malvertising**, **scareware/fake updates**, and **browser notification hijacking**.

In this lab, I compared a clean baseline website (`wikipedia.org`) against a movie streaming domain (`5movierulz[.]mortgage`) using `urlscan.io` telemetry and verified local **DNS** and **TLS SNI** visibility in **Wireshark**.

---

## 2. Core Concepts Covered (50% Theory Foundation)
Full concept notes are saved in [`notes/day1-day2-concepts.md`](notes/day1-day2-concepts.md):
- **DNS:** Domain resolution and third-party/newly registered domain visibility.
- **HTTP Redirects (301 / 302 / 307):** Benign HTTPS/canonical upgrades vs. ad/redirect chains.
- **HTTPS & TLS SNI:** Encrypted payload vs. visible SNI domain in `Client Hello`.
- **Malvertising & Click Traps:** Pop-unders and event-driven outgoing ad links.
- **IOCs & Defanging:** Safe formatting (`hxxp://`, `[.]`) for analysis and sharing.

---

## 3. Baseline vs. Target Comparison (`urlscan.io`)

| Metric | Clean Baseline (`wikipedia.org`) | Target Site (`5movierulz[.]mortgage`) | Analyst Observation |
| :--- | :--- | :--- | :--- |
| **HTTP Requests** | `7` | `43` | ~6x higher request volume on target |
| **Contacted Domains** | `2` | `7` | Multiple external/ad/analytics domains |
| **Contacted IPs** | `1` (1 country) | `8` (2 countries) | Distributed infrastructure & CDNs |
| **HTTPS Ratio** | `100%` | `95%` | Partial non-HTTPS traffic observed |
| **Transfer Size** | `80 kB` | `566 kB` | Heavier page/asset payload |
| **Redirects & Links** | `HTTP 307` & `301` (`http://www.wikipedia.com/` -> `https://www.wikipedia.org/`) | No immediate auto-redirect on load; outgoing link to `yamaexchange[.]com/ad/visit[.]php?al=1` | Safe HTTPS/canonical redirect vs. click-oriented ad-exchange link |

### Evidence Screenshots (`urlscan.io`)
**1. Wikipedia Clean Baseline Stats (`7` Requests, `100%` HTTPS, `80 kB` Transfer)**
![Wikipedia Page Stats](screenshots/01-wikipedia-page-stats.png)

**2. Wikipedia Benign Redirects (`HTTP 307` & `HTTP 301`)**
![Wikipedia Redirects](screenshots/02-wikipedia-redirects.jpeg)

**3. Target Piracy Site Page Stats (`43` Requests, `7` Domains, `8` IPs)**
![5movierulz Page Stats](screenshots/03-5movierulz-page-stats.jpeg)

**4. Target Outgoing Ad-Exchange Link (`yamaexchange.com/ad/visit.php?al=1`)**
![5movierulz Outgoing Links](screenshots/05-5movierulz-links.jpeg)

---

## 4. Domain & Noise Filtering Analysis
Out of the **7 domains** observed on `5movierulz[.]mortgage`:
- **Legitimate Infrastructure / Analytics (Avoid Blind Global Blocking):**
  - `google-analytics[.]com`
  - `googletagmanager[.]com`
  - `cloudflareinsights[.]com`
- **High-Risk / Newly Registered / Ad-Tracker Ecosystem (Investigate & Block):**
  - `5movierulz[.]mortgage` (newly registered / rotating domain pattern)
  - `acscdn[.]com` (ad CDN)
  - `yamaexchange[.]com` (ad-exchange traffic)
  - `usrpubtrck[.]com` (recent publisher tracking domain)

![5movierulz Contacted Domains](screenshots/04-5movierulz-domains.jpeg)

---

## 5. Wireshark Local Telemetry Verification
Captured local Wi-Fi baseline traffic (`2,669` total packets) and validated display filters:
- **`dns` filter (`66` displayed packets):** Observed local host (`192.168.0.113`) querying DNS via gateway (`192.168.0.1`) across background services.

![Wireshark DNS Baseline](screenshots/06-wireshark-dns-baseline.png)

- **`tls.handshake.type == 1` filter (`31` displayed packets):** Confirmed **TLSv1.3 Client Hello** packets expose the **SNI** domain even over encrypted connections.

![Wireshark TLS SNI Baseline](screenshots/07%20wireshark%20tls%20sni%20baseline.png)

---

## 6. Defanged IOCs
- **Domain:** `5movierulz[.]mortgage`
- **Ad / Tracker Domains:** `acscdn[.]com`, `yamaexchange[.]com`, `usrpubtrck[.]com`
- **Observed Outgoing Ad URL:** `hxxps://yamaexchange[.]com/ad/visit[.]php?al=1`

---

## 7. SOC & Defensive Recommendations
1. **DNS / Web Filtering:** Block known malvertising/ad-tracker domains and monitor **Newly Registered Domains (NRDs)** via threat intelligence feeds.
2. **Browser Hardening:** Disable intrusive web push notifications where unnecessary and enforce modern ad/script blocking in enterprise browsers.
3. **SOC Triage Playbook:** Correlate proxy/DNS logs with TLS SNI and outbound ad-exchange URLs when investigating users who visited high-risk streaming portals.
