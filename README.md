# — *Educational Use & Authorized Testing Only*

> **Legal & Ethical Notice (READ BEFORE USING)**  
> This tool is **intended exclusively** for educational purposes, research, and authorized security testing. Running attacks or conducting phishing, credential harvesting, or malware distribution against networks/devices for which you do **not** have explicit written permission is illegal and unethical. The author and contributors accept **no responsibility** for misuse or damage caused by this code. **Use responsibly and only in permitted environments.**

---

## 📌 Summary
An educational implementation to explore captive-portal behavior and Wi-Fi mechanics inside a **controlled lab environment**. This repository intentionally **does not** include operational instructions for real-world attacks.

---

## ✨ Key Features (high-level, non-operational)

- **Interactive CLI** (built with `rich`) — guides users through lab scenarios.  
- **Network scanning (conceptual)** — detection of SSIDs for simulated exercises.  
- **Simulated captive portal** — an educational server used to evaluate login flows in controlled settings.  
- **UI templates** — test pages intended for usability and detection studies (not for phishing).  
- **Activity logging** — stores lab logs for analysis (use only test data).  
- **Artifact delivery (lab-only)** — serve installers or test artifacts inside an isolated network.  
- **Simulated service management** — abstractions for interacting with network services inside labs.

---

## ⚙️ How It Works (Conceptual — NOT operational)

1. **Interface detection (conceptual)** — identifies network interfaces in the test environment.  
2. **Target selection (simulated)** — choose an SSID from a lab-only list.  
3. **Test AP instantiation** — launch a point-of-access inside an isolated lab with the chosen SSID.  
4. **DNS/DHCP assignment (simulated)** — assign IPs within the lab network for devices under test.  
5. **Traffic redirection to test portal** — route test traffic to the educational captive portal.  
6. **Interaction capture** — store logs and metrics for post-test analysis.  
7. **Cleanup** — restore the environment to its original state after testing.

> **Note:** The above steps are conceptual descriptions for teaching and documentation. They do **not** include any executable commands or guidance that could be used maliciously outside a lab.

---

## 🧪 Intended Use Cases

- Virtual machine labs (no connection to production Internet).  
- Courses and workshops with consenting participants and lab devices.  
- Academic research on detection and mitigation methods for captive portals.  
- Internal audits performed with explicit written authorization.

---

## ✅ Pre-test Safety Checklist

- [ ] Obtain **written permission** from the owner of the network and devices.  
- [ ] Ensure the test environment is **isolated** from production and the public Internet.  
- [ ] Use **only** test/fake credentials and test data.  
- [ ] Log participants, scope and start/end times.  
- [ ] Have a clear restore plan to revert any changes.  
- [ ] Notify relevant internal teams (Legal, IT, Security) before starting.

---

## 🔒 Data Handling & Privacy

- Keep test data separate from real user data.  
- Retain logs only as long as necessary for analysis.  
- Encrypt or securely delete logs containing sensitive information from tests.  
- Never publish or share participant data without explicit consent.

---
