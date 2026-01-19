# Response Workflow: Tech Support Scams

**Definition:** Scare tactics (pop-ups, cold calls) convincing victims to grant remote access (RAT) to "fix" a non-existent problem.

## Phase 1: Kill the Connection (First 15 Minutes)
*   [ ] **Disconnect Internet:** Unplug Ethernet, turn off Wi-Fi immediately. This cuts the remote link (AnyDesk, TeamViewer, UltraViewer).
*   [ ] **Hard Shutdown:** If you cannot close the windows or lose control of the mouse, hold the power button for 10 seconds to force shutdown.

## Phase 2: System Clean-up (Offline)
*   [ ] **Boot into Safe Mode:** (Optional but safer).
*   [ ] **Uninstall Remote Software:** Go to Control Panel > Programs. Look for "AnyDesk", "TeamViewer", "Supremo", "LogMeIn", or anything installed *today*. Uninstall it.
*   [ ] **Check Startup Items:** Ensure no malicious scripts launch on boot.

## Phase 3: Financial Lockdown (Online from Safe Device)
*   *Do NOT log into your bank from the compromised computer yet.*
*   [ ] **Call Bank:** Tell them "My computer was remotely accessed by a scammer who may have viewed my screen while I was logged in."
*   [ ] **Request Account Freeze:** If the screen went black during the call, they were likely initiating a transfer.

## Phase 4: Remediation
*   [ ] **Malware Scan:** Run a deep scan once back online.
*   [ ] **Scam Bait:** Did you buy Gift Cards?
    *   *If Yes:* Call the card issuer immediately (Amazon, Apple, Target). If the card hasn't been redeemed, they *might* limit it. (Rate: Low success, but worth trying).

## Phase 5: Prevention
*   Install an Ad Blocker (uBlock Origin) to prevent fake virus pop-ups.
*   Rule: Microsoft/Apple will NEVER call you to fix your computer.
