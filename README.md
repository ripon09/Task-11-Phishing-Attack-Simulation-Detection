# Task 11: Phishing Attack Simulation & Detection 🎣

![Project Type](https://img.shields.io/badge/Project-Cybersecurity--Awareness-blue)
![Tool](https://img.shields.io/badge/Tools-GoPhish-red)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview
This project demonstrates a controlled **Phishing Attack Simulation** designed to test and improve social engineering awareness. Using the **GoPhish** open-source framework, I simulated a realistic email phishing campaign to identify vulnerabilities in user behavior and document the technical indicators (red flags) used by attackers.

**Disclaimer:** *This simulation was conducted in a strictly controlled environment for educational purposes. No real credentials were stolen, and all participants were informed of the simulation's intent.*

---

## 🛠 Tools Used
* **GoPhish:** The primary phishing framework for campaign management.
* **SMTP Provider:** (e.g., Mailtrap / Gmail / SendGrid) for email delivery.
* **HTML/CSS:** For creating deceptive landing pages.
* **Alternatives:** Manual phishing templates (included in `/templates` folder).

---

## 🚀 Mini Guide & Workflow

### 1. Understanding Phishing Attacks
Analyzed common phishing vectors:
* **Spear Phishing:** Targeted attacks at specific individuals.
* **Credential Harvesting:** Deceptive pages designed to steal logins.
* **Link Manipulation:** Using look-alike domains or hidden URLs.

### 2. Creating Fake Email Templates
Crafted a high-pressure email template using GoPhish's HTML editor.
* **Scenario:** A "Urgent Security Alert" regarding an unauthorized login attempt.
* **Lure:** A button leading to a "Password Reset" page.

### 3. Setting Up the Landing Page
Imported a legitimate-looking login page to host on the GoPhish server.
* **Tactics:** Used official logos and brand colors to build false trust.
* **Data Capture:** Configured the page to log "Submit" events without storing sensitive passwords.

### 4. Sending Test Phishing Emails

Launched the campaign to a defined group of test users (User Group 1).
* **Sending Profile:** Configured SMTP settings to bypass basic spam filters.

### 5. Tracking Responses
Monitored the GoPhish Dashboard in real-time to track:
* **Email Opens:** Who viewed the message.
* **Link Clicks:** Who was lured to the landing page.
* **Data Submitted:** Who fell for the final credential harvest.

---

## 🔍 Identifying Red Flags
During the simulation, the following "Attack Indicators" were documented for the prevention report:
1.  **Mismatched Sender Address:** The "From" header did not match the official domain.
2.  **Generic Salutations:** "Dear Customer" instead of a personal name.
3.  **Sense of Urgency:** Threats of account suspension to trigger impulsive actions.
4.  **Suspicious URL:** Hovering over the link revealed a non-official IP or domain.

---

## 📊 Deliverables: Phishing Simulation Report
The full report is available in the `/docs` folder, featuring:
* **Executive Summary:** Overall click-through rate (CTR).
* **User Statistics:** Success/Failure metrics across different departments.
* **Recommendations:** Proposed training sessions based on simulation findings.

---

## 🎓 Final Outcome: Social Engineering Awareness
The primary goal was successfully achieved: **increased organizational resilience.**
* Provided "Just-in-Time" training for users who clicked.
* Established a baseline for human-risk metrics.
* Developed a "Report Phishing" protocol for future real-world incidents.

---

## ⚙️ How to Run This Lab
1.  Download GoPhish from [getgophish.com](https://getgophish.com).
2.  Run the binary: `./gophish`
3.  Access the Admin Console at `https://localhost:3333`.
4.  Import the templates provided in this repo's `/templates` directory.

---
