# Glass TOS Compliance Checklist

> Use this checklist to audit your current Terms of Service against the Glass TOS Standard v1.0.
> Complete all items before submitting for certification.
> Each item maps to a Glass TOS principle and a TOScan scoring dimension.

**How to use this:**
- [ ] = required action
- Mark each item PASS / FAIL / NOT APPLICABLE
- Any FAIL blocks certification at that tier — see `CERTIFICATION_TIERS.md`

---

## SECTION 1 — Plain Language (Principle 1)

*Maps to TOScan dimension: Plain Language — 15 points*

- [ ] **1.1** Every section of the TOS includes a plain-language summary in bold at the top of that section
- [ ] **1.2** Every section includes a "What this means for you" statement at the bottom
- [ ] **1.3** Legal terms with specific precedent history are followed immediately by a plain-language explanation in parentheses
- [ ] **1.4** The document has been reviewed for reading level — target is accessible to a non-lawyer adult
- [ ] **1.5** No section relies on cross-references to other documents without including a plain-language summary of the referenced terms inline

---

## SECTION 2 — Mandatory Acknowledged Summary (Principle 2)

*Maps to TOScan dimension: Forced Acknowledgment — 5 points*

- [ ] **2.1** A forced-read summary card is presented to users before the accept button activates
- [ ] **2.2** The summary card lists every clause that limits user rights, IP, or legal recourse
- [ ] **2.3** The summary card states clearly what data is collected and whether it is used for AI training
- [ ] **2.4** The summary card confirms whether the user retains full IP ownership
- [ ] **2.5** The summary card discloses all liability caps in plain dollar terms
- [ ] **2.6** The accept button is disabled for a minimum of 60 seconds while the summary is displayed
- [ ] **2.7** Users must check at least three acknowledgment boxes (IP ownership, data training, dispute resolution) before the accept button activates
- [ ] **2.8** Acceptance is logged with a timestamp and the version of the TOScan report shown at acceptance

---

## SECTION 3 — Mutual Protections (Principle 3)

*Maps to TOScan dimension: Mutual Protections — 20 points*

- [ ] **3.1** The indemnification clause protects BOTH parties — not only the platform
- [ ] **3.2** The platform is indemnified against user misuse AND the user is indemnified against platform-caused third-party IP claims
- [ ] **3.3** The right to update terms includes a corresponding user right: 30-day advance notice + right to exit with a pro-rated refund
- [ ] **3.4** The right to terminate for cause includes a corresponding user right: 7-day cure period + pro-rated refund on termination
- [ ] **3.5** The liability cap does NOT apply to cases of gross negligence or willful misconduct by the platform
- [ ] **3.6** No "sole discretion" clause exists without a corresponding user appeal mechanism
- [ ] **3.7** No uncapped user indemnification clause exists without a corresponding company indemnification clause of equivalent scope

**Verify these exact phrases are ABSENT from the document:**
- [ ] **3.8** "at our sole discretion" without an appeal mechanism
- [ ] **3.9** "hold us harmless" without a corresponding "we hold you harmless"
- [ ] **3.10** "without limitation" applied to user liability
- [ ] **3.11** "without liability" applied to platform actions

---

## SECTION 4 — Zero Exploitation Clauses (Principle 4)

*Maps to TOScan dimensions: IP Ownership (20 points) + Data & AI Training Rights (10 points)*

**Verify these clauses are ABSENT:**
- [ ] **4.1** No "perpetual" license to user content for commercial use
- [ ] **4.2** No "irrevocable" license to user content
- [ ] **4.3** No "royalty-free" commercial license to user content
- [ ] **4.4** No right to "sublicense" user content to third parties
- [ ] **4.5** No right to sell, broker, or commercially exploit user data or prompts
- [ ] **4.6** No default opt-in to AI training data collection — opt-in must be explicit and separate
- [ ] **4.7** No class action waiver
- [ ] **4.8** No mandatory binding arbitration as the ONLY dispute pathway
- [ ] **4.9** No termination without notice clause for non-emergency violations
- [ ] **4.10** No "any purpose" license to user content

**Verify these clauses ARE PRESENT:**
- [ ] **4.11** "You retain" or "you own" language for user-created content
- [ ] **4.12** Platform license to user content is explicitly described as "limited, non-exclusive, non-transferable, revocable"
- [ ] **4.13** Platform license ends when the user closes their account
- [ ] **4.14** Separate opt-in required for AI training use — this opt-in cannot be bundled into the main TOS agreement
- [ ] **4.15** Opting out of AI training does not degrade service functionality

---

## SECTION 5 — Dispute Resolution (Principle 5)

*Maps to TOScan dimension: Transparent Dispute Path — 15 points*

- [ ] **5.1** Tier 1 (under $500): Automated or smart contract resolution within 48 hours is available
- [ ] **5.2** Tier 2 ($500–$10,000): Neutral arbitration with user-selected arbitrator from a pre-approved list
- [ ] **5.3** Tier 2: Arbitration costs are split equally between company and user — company cannot select or pay the arbitrator independently
- [ ] **5.4** Tier 3 (above $10,000 or at user's election): Full court access is available — not waived
- [ ] **5.5** No clause prevents the user from choosing Tier 3 regardless of dispute amount
- [ ] **5.6** No class action ban
- [ ] **5.7** Audit trail records (platform logs, transaction records) are agreed to be admissible as forensic evidence in Tier 2 and Tier 3

---

## SECTION 6 — Termination with Notice (Principle 3 / Billing)

*Maps to TOScan dimension: Termination with Notice — 15 points*

- [ ] **6.1** Platform provides 7-day advance notice before terminating an account for cause
- [ ] **6.2** User has an opportunity to cure the violation during the notice period — termination is not automatic
- [ ] **6.3** Pro-rated refunds are issued for unused prepaid subscription periods on any termination
- [ ] **6.4** Cryptocurrency payments carry the same refund rights as fiat payments
- [ ] **6.5** Termination by the platform for cause that is later found to be in error results in a full refund of the billing period
- [ ] **6.6** Unused credits expire after at least 365 days — not sooner
- [ ] **6.7** Users receive 30-day advance notice before credit expiration
- [ ] **6.8** Refund requests for unused credits are accepted within at least 72 hours of purchase
- [ ] **6.9** Price changes include 30-day advance notice + right to cancel with pro-rated refund and no penalty

---

## SECTION 7 — IP Ownership (Principle 4 extended)

*Maps to TOScan dimension: IP Ownership — 20 points*

- [ ] **7.1** The document includes an explicit IP ownership statement: "You retain full copyright and all intellectual property rights in any content you create using this platform"
- [ ] **7.2** The platform's license to user content is explicitly limited to "operating the service" — no broader commercial use
- [ ] **7.3** The platform explicitly states it cannot sell user content
- [ ] **7.4** The platform explicitly states it cannot sublicense user content
- [ ] **7.5** The platform explicitly states it cannot use user content to train AI models without separate written opt-in
- [ ] **7.6** If the platform generates AI output from user input, the document clearly states who owns that output and discloses the underlying model provider
- [ ] **7.7** User configurations, templates, and agent designs (if applicable) are explicitly the user's intellectual property
- [ ] **7.8** Users may export their full configuration or data at any time in a portable format

---

## SECTION 8 — Data & AI Training Rights (Principle 6)

*Maps to TOScan dimension: Data & AI Training Rights — 10 points*

- [ ] **8.1** Default data position is zero-retention — inputs and outputs are not stored beyond the session unless the user explicitly opts in
- [ ] **8.2** AI training opt-in is a separate, standalone agreement — it is NOT bundled into the main TOS acceptance flow
- [ ] **8.3** Opting out of data retention or AI training does not reduce service functionality in any way
- [ ] **8.4** If a user opts in to data sharing, the license is limited to the specific stated purpose disclosed at opt-in
- [ ] **8.5** The data sharing license is revocable — users may withdraw at any time
- [ ] **8.6** Withdrawn data must be purged within 30 days of revocation
- [ ] **8.7** User data is never sold to third parties
- [ ] **8.8** Anonymization alone does not constitute permission to sell or broker aggregated user data
- [ ] **8.9** Users on organizational accounts retain individual privacy rights that cannot be fully overridden by admin configuration

---

## SECTION 9 — TOScan Report (Required for all certified tiers)

- [ ] **9.1** A TOScan report has been generated for the current version of this TOS
- [ ] **9.2** The TOScan report is presented to users before the accept button activates — not after
- [ ] **9.3** The TOScan report version is logged alongside acceptance timestamps
- [ ] **9.4** When the TOS is updated, a new TOScan report is generated before the updated TOS takes effect

---

## SCORING SUMMARY

After completing this checklist, tally your results and cross-reference with `CERTIFICATION_TIERS.md` to determine your eligible certification tier.

| Section | Items | Your Result |
|---------|-------|-------------|
| 1 — Plain Language | 5 items | /5 |
| 2 — Forced Acknowledgment | 8 items | /8 |
| 3 — Mutual Protections | 11 items | /11 |
| 4 — Zero Exploitation | 15 items | /15 |
| 5 — Dispute Resolution | 7 items | /7 |
| 6 — Termination with Notice | 9 items | /9 |
| 7 — IP Ownership | 8 items | /8 |
| 8 — Data & AI Training | 9 items | /9 |
| 9 — TOScan Report | 4 items | /4 |
| **TOTAL** | **76 items** | **/76** |

---

*Glass TOS v1.0 — The In Motion Standard / XMK — Kyle Schmutzler*
*This checklist is free to use and reproduce with attribution.*
