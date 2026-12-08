# Cyber Defense Toolkit — Client-Side Security Suite

A zero-knowledge, client-side cybersecurity web application built with Vanilla JavaScript and the native **Web Crypto API**. Designed for defensive security education, cryptographic verification, and phishing awareness—running 100% locally in the browser with zero external server communication.

---

## Core Security Modules

1. **Password Entropy & Strength Analyzer:**
   - Calculates mathematical password entropy ($E = L \times \log_2(R)$) in bits.
   - Estimates offline brute-force crack times against modern GPU cracking rigs.
   - Detects weak patterns (repeated characters, sequential strings, common weak terms).
   - Includes a cryptographically secure password generator powered by `crypto.getRandomValues()`.

2. **Client-Side AES-256-GCM Vault & Cryptographic Hashing:**
   - Encrypts and decrypts text locally using **AES-256-GCM** with **PBKDF2-SHA256** key derivation (100,000 iterations) and random salt/IV per encryption.
   - Generates real-time **SHA-256** and **SHA-512** cryptographic digests for data integrity verification.

3. **Phishing URL Inspector:**
   - Analyzes suspicious URLs for common phishing indicators: missing HTTPS, IP-based hosts, misleading `@` credentials, excessive subdomains, suspicious TLDs, URL shorteners, and homograph/punycode (`xn--`) spoofing.
   - Outputs an instant risk score and actionable security breakdown.

---

## Tech Stack

- **Frontend:** HTML5, CSS3 (Responsive Dark-Mode Security Dashboard), Vanilla JavaScript
- **Cryptography:** Browser-native `Web Crypto API` (`SubtleCrypto` — AES-GCM, PBKDF2, SHA-256, SHA-512)
- **Privacy Architecture:** 100% Client-Side Execution (No data leaves the user's device)

---

## Author

**Thabit Abdullah Yahya Salem Suwaid**  
Aspiring Computer Science Student — Defensive Cybersecurity & Web Engineering
