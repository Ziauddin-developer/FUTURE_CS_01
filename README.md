# FUTURE_CS_01
# 🛡️ OWASP Juice Shop Penetration Testing
<p align="center">
  <img src="https://user-images.githubusercontent.com/44051034/110214870-76676300-7ecb-11eb-896e-c6e8e04e9083.png" width="200" alt="Juice Shop Logo">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Internship-Future%20Intern-blue?style=for-the-badge" alt="Future Intern">
  <img src="https://img.shields.io/badge/Skill-Cyber%20Security-red?style=for-the-badge" alt="Cyber Security">
  <img src="https://img.shields.io/badge/Tools-Burp%20Suite%20%26%20Kali-orange?style=for-the-badge" alt="Tools">
</p>

---

## 📝 Project Overview
During my internship at **Future Intern**, I conducted a comprehensive **Penetration Test** on the OWASP Juice Shop. The goal was to identify, exploit, and document security vulnerabilities within the application.

---

## 🚀 Vulnerabilities Exploited

### 🛠️ Authentication Bypass (SQL Injection)
* **Status:** `Fixed` ✅
* **Description:** Used SQLi to bypass the login form and gain Admin access.
* **Payload:** `' OR 1=1 --`

### 🛒 IDOR (Insecure Direct Object Reference)
* **Status:** `High Risk` ⚠️
* **Description:** Manipulated `basketId` to view other users' private shopping carts.

### 💉 DOM-based XSS
* **Status:** `Exploited` 🔥
* **Description:** Injected malicious iframe into the search bar to trigger JavaScript execution.

### 🔐 Administrative Access
* **Status:** `Broken Access Control` 🚫
* **Description:** Accessed the hidden `/administration` panel without proper permissions.

---

## 🧰 Tech Stack & Tools
<p align="left">
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat&logo=burpsuite&logoColor=white" />
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Markdown-000000?style=flat&logo=markdown&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" />
</p>

---

## 📊 Methodology
1. **Reconnaissance:** Mapping application structure.
2. **Analysis:** Identifying input vectors and logic flaws.
3. **Exploitation:** Using Burp Suite to confirm vulnerabilities.
4. **Reporting:** Documenting findings and remediation steps.

---

## 📁 Repository Structure
```text
├── Screenshots/         # PoC (Proof of Concept) images
├── Report/              # Full PDF Penetration Test Report
└── README.md            # Project Overview
