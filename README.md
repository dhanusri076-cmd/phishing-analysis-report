# Case Study: Anatomy of a Fake Internship & Fee-Fraud Scam

## Overview
During my internship search, I encountered a fraudulent recruitment campaign impersonating a major IT services company. The threat actors offered a "Training + 1-Month Internship" program and attempted to collect an upfront registration fee of ₹4,000 (split into an initial ₹1,000 payment link followed by ₹3,000). 

Through basic document inspection and verification, I identified multiple Indicators of Compromise (IoCs) and avoided the scam.

---

## Attack Flow (How the Scam Worked)
1. **The Lure:** Unsolicited outreach promising a guaranteed internship with a well-known tech brand after a paid training period.
2. **Financial Hook:** Requesting ₹4,000 total, lowered to an urgent ₹1,000 "slot-booking" payment via a third-party payment link to reduce hesitation.
3. **Fake Authority:** Sending an "Alliance Agreement" document to make the offer appear legally binding and official.

---

## Red Flags & Forensic Findings
* **1. Advance-Fee Fraud Pattern:** Legitimate enterprise companies do not charge students money for internships or mandatory pre-internship training.
* **2. Outdated Document Template (Year Mismatch):** Although the scam occurred in **2026**, the attached "Alliance Agreement" was dated **2024**—a common sign of scammers reusing stolen or old PDF templates.
* **3. Improvised Document Tampering:** When I questioned the 2024 date, the scammer hastily edited the text and sent back a revised document dated **2027** (a future year that did not even match the current calendar year).
* **4. Unofficial Payment Channels:** Asking for money through external payment links rather than official corporate portals.

---

## Key Security Takeaways & Prevention
* **Verify Document Metadata & Dates:** Always read official letters carefully for mismatched years, poor formatting, or signs of quick PDF editing.
* **Never Pay to Work:** Treat any "training fee" or "security deposit" required for an internship as an immediate red flag.
* **Verify via Official Channels:** Cross-check internship openings directly on the company's official careers website rather than trusting links sent over messaging apps.
