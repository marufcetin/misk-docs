# SMTP Email Configuration Guide

**Last Updated:** 2026-11-14 | **Framework:** Misk Framework v4 | **Author:** Maruf Çetin

This guide explains how to configure the SMTP settings required for the system to send emails such as order notifications, membership confirmations, and password resets.

## 1. General SMTP Settings (Standard)

If you are using your own mail server or a custom mail service, you need to fill in the following fields:

*   **SMTP Host:** Your mail server address (e.g., `mail.yoursite.com`).
*   **SMTP Port:** 
    *   `587` (Recommended — for TLS/STARTTLS)
    *   `465` (For SSL)
*   **SMTP User:** Your full email address (e.g., `info@yoursite.com`).
*   **SMTP Password:** Your email account password.
*   **SMTP Auth:** Should generally be left `Enabled` (LOGIN/PLAIN).

---

## 2. Setup with Popular Service Providers

Major email providers (Gmail, Outlook, etc.) do not allow connections with your standard password due to strict security policies. You must generate an **"App Password"** for these services.

### A. Gmail Configuration
1.  Enable **2-Step Verification** on your Google Account.
2.  Go to the [App Passwords](https://myaccount.google.com/apppasswords) page.
3.  Under "Select app", choose `Other`, enter `E-Commerce` as the name, and generate a password.
4.  **Admin Panel Settings:**
    *   **Host:** `smtp.gmail.com`
    *   **Port:** `587`
    *   **User:** `youraddress@gmail.com`
    *   **Password:** The 16-character code obtained from Google.

### B. Outlook / Hotmail Configuration
1.  Make sure **Two-Step Verification** is enabled on your Microsoft account.
2.  Create an **App Password** from your security settings.
3.  **Admin Panel Settings:**
    *   **Host:** `smtp.office365.com`
    *   **Port:** `587`
    *   **User:** `youraddress@outlook.com` (or hotmail.com)
    *   **Password:** The app password you generated.

### C. Yandex Configuration
1.  In Yandex Mail settings, go to the **"Email clients"** section.
2.  Check the option to allow sending via SMTP through Yandex.
3.  Generate an **App Password** from your account settings.
4.  **Admin Panel Settings:**
    *   **Host:** `smtp.yandex.com`
    *   **Port:** `465`
    *   **User:** `youraddress@yandex.com`
    *   **Password:** Yandex app password.

### D. Yahoo Configuration
1.  Go to the Account Security page.
2.  Click **"Generate app password"** to create a password.
3.  **Admin Panel Settings:**
    *   **Host:** `smtp.mail.yahoo.com`
    *   **Port:** `465` or `587`
    *   **User:** `youraddress@yahoo.com`
    *   **Password:** The app password you generated.

---

## 3. Summary Comparison Table

| Provider | SMTP Host | Port | Security Type |
| :--- | :--- | :--- | :--- |
| **Gmail** | `smtp.gmail.com` | `587` | STARTTLS |
| **Outlook** | `smtp.office365.com` | `587` | STARTTLS |
| **Yandex** | `smtp.yandex.com` | `465` | SSL |
| **Yahoo** | `smtp.mail.yahoo.com` | `465` | SSL |

---

## 4. Common Issues and Solutions

*   **Error: Connection Timeout:** Your server's outbound traffic on port 587 or 465 may be blocked by a firewall. Contact your hosting provider.
*   **Error: Authentication Failed:**
    *   Make sure you copied the app password correctly.
    *   Verify that two-step verification is enabled.
*   **Emails Going to Spam:**
    *   Ensure the sender address (From) matches the SMTP username.
    *   Add **SPF**, **DKIM**, and **DMARC** records to your domain's DNS settings.

---
*Note: For your security, never share your SMTP passwords with anyone. Our system stores these passwords encrypted in the database using high-security (AES-256-GCM) encryption.*
