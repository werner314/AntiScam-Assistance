# Response Workflow: Phishing & Account Compromise

**Definition:** Client clicked a malicious link or provided credentials to a fake site/service.

## Phase 1: Immediate Containment (First 2 Hours)
*   [ ] **Disconnect:** If malware is suspected, disconnect device from internet (Wi-Fi/Ethernet).
*   [ ] **Password Reset:** Immediately change passwords for the compromised account AND any other accounts using the same password. Use a different, safe device to do this.
*   [ ] **Revoke Session/Tokens:** In account settings, look for "Log out of all devices" or "Active Sessions" and terminate unknown sessions.
*   [ ] **Enable 2FA:** Turn on Multi-Factor Authentication (MFA) immediately. Use an App (Google Auth/Authy) or Hardware Key (YubiKey) rather than SMS if possible.

## Phase 2: Assessment & Reporting (Hours 2-24)
*   [ ] **Check for Forwarding:** (Crucial for Email Phishing) Check email settings for hidden "Forwarding Rules" or "Filters" that send your mail to the scammer. Delete them.
*   [ ] **Scan Device:** Run a full Antivirus/Anti-malware scan (Malwarebytes, Windows Defender).
*   [ ] **Contact Institution:** If banking/card info was entered, call the bank fraud department immediately.

## Phase 3: Recovery & Strengthening (Week 1)
*   [ ] **Monitor Accounts:** Watch statements closely for unauthorized transactions.
*   [ ] **Identity Monitoring:** Check HaveIBeenPwned.com to see what data was leaked.
*   [ ] **Education:** Review how to spot URL discrepancies (e.g., `paypal-support.com` vs `paypal.com`).

## Phase 4: Long-Term Protocol
*   Switch to a Password Manager (Bitwarden, 1Password) to generate unique passwords for every site.
*   Implement hardware security keys for critical accounts (Email, Finance).
