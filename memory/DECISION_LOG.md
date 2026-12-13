# Decision Log: Why OpenSkill-VC (Option A / Track 5) Was Selected

This document records the core technical, institutional, and strategic decisions made for the Kishoreganj University (KiU) AI4DPI University Research Partnerships proposal and accompanying B.Sc. CSE research specification, so any future session or collaborator understands **what** was chosen and **why**.

---

## 1. Research Track & Topic Selection: Option A (Track 5) Over Alternatives

| Candidate Option | Track | Verdict | Primary Reasons (Evidence-Based) |
|---|---|---|---|
| **Option A: OpenSkill-VC** (Migrant Worker W3C Verifiable Skill Credentials + Permissioned Blockchain Trust Registry) | **Track 5** (Single Primary Track) | **SELECTED** | **100% PI publication match:** Dr. Md. Biplob Hossain's 2025 Okayama PhD and Springer/IEEE papers center directly on blockchain ECC key sharing, zk-SNARKs, and cryptographic authentication. **Strong local proof:** Kishoreganj ranked 6th nationwide in migrant outflow (44,292 workers in 2023, RMMRU) and top-10 in poverty despite ~USD 465M remittances (Dec 2026). **Zero direct overlap:** No existing W3C VC / MOSIP Inji migrant skill project found in Bangladesh. **Policy alignment:** Complements FY26-27 Smart Skill Bank (Jun 2026) & BRIDGE Wallet (ECNEC Dec 8, 2026). **Lower operational/ethics risk:** Zero biometric capture and no GPU/camera hardware purchases required. |
| **Option B: Face Verification + Open-Source PAD for Elderly / Allowance Recipients** | Track 3 & 4 | **DEFERRED / ARCHIVED** | Although Bangladesh evidence is compelling (DSS 12.8M beneficiaries, worn elderly fingerprints acknowledged by DSS in Aug 2025, Bangladesh Bank BRPD-1 Circular 08 fallback mandate effective Sep 2026, zero BD PAD datasets), it **does not match Dr. Biplob Hossain's verified publication record** (zero CV/biometrics publications), requires hardware/cameras prohibited under fixed-asset rules, and carries severe human-subject IRB + Guideline §9.2 data-ownership risk. (Verified research preserved in `memory/VERIFIED_SOURCES.md` for future work if a CV Co-PI joins.) |
| **Cross-Track (Track 5 + Track 3/4)** | Track 5 + 3/4 | **REJECTED** | Guideline v2.0 evaluates feasibility (Criterion 4 = 20%); combining two independent engineering domains at a young department (est. 2020/2022) creates severe delivery over-commitment risk. |
| **Idea 4: Passport Process Automation** | Other | **REJECTED** | Main pain point (police verification) was already removed via gazette; remaining biometric enrollment involves DIP and likely international e-passport physical requirements. |
| **KiU Student Transcripts Only** | Track 5 | **REJECTED** | University students are not a named marginalized group (criterion explicitly requires marginalized/vulnerable populations), and academic transcripts overlap ShikkhaChain (arXiv 2508.05334) and DIU's 2018 blockchain app. |

---

## 2. Budget Decision: USD 58,500 vs. USD 100,000 Ceiling

- **Selected Total:** **USD 58,500** (`WP1: USD 33,200 [56.8%]` | `WP2: USD 14,500 [24.8%]` | `WP3: USD 10,800 [18.5%]`), leaving `USD 41,500` below the `USD 100,000` ceiling.
- **Why:**
  1. **Explicit AIT Rule:** Both the FAQ and Template Appendix D warn that USD 100,000 is a ceiling, not a target, and over-asking counts as **delivery risk** during evaluation (Criterion 5 = 20%).
  2. **Institutional Reality (Appendix B.4):** Because KiU began academic operations in 2021-22 with no large international grant history listed publicly, a disciplined USD 58,500 budget grounded in local Bangladesh pay scales demonstrates realistic capacity and value for money.
  3. **Strict Eligibility Compliance:** Zero fixed assets (compute uses 24-month cloud VPS subscriptions) and zero indirect/overhead costs; explicitly budgets `USD 2,800` in WP2 (`2.5.1`) to cover hotel and meals for 4 visiting AIT ToT trainers as mandated by the AIT FAQ.

---

## 3. Team & Governance Decisions

- **Principal Investigator (PI):** **Dr. Md. Biplob Hossain** (Assistant Professor, CSE, KiU; MEXT PhD 2025 in Information & Communication Systems). An institutional faculty PI is required because grants are awarded to universities, not students.
- **Proposed Co-PI:** **Md. Sabab Zulfiker** (Chairman, Dept. of CSE, KiU) — marked `[PROPOSED CO-PI - CONFIRM CONSENT]` until confirmed in person. Provides departmental governance, curriculum adoption oversight, and continuity.
- **Technical Lead:** **Md. Sarafat Hossain** (B.Sc. CSE student, 1st in department, GitHub `Sarafat49`). AIT guidelines and all 39 FAQs do not prohibit students on key personnel lists (CV <= 3 pages), and pairing Sarafat with 2 part-time Junior RAs recruited in Month 1 directly mitigates his expected July 2027 graduation transition.
- **WP2 Trainee Target (`20-25`):** Resolved the discrepancy between the call webpage (`at least 25`) and Guideline v2.0 / Template / FAQ (`at least 20`) by targeting **25 nominated participants (minimum 20 completing certification)**, plus 4 Stage 2 workshops reaching `>=50` participants each (`>=200` total).

---

## 4. Document 4 & Contingency Strategy (Plan A vs. Plan B)

- **Critical Live Portal Finding:** While the Word Template (§1.4) labels Document 4 (`Evidence of Government Engagement`) as `(optional)`, browser inspection of `https://ai4dpi.ait.ac.th/call-for-proposal/` verified that **Document 4 is marked `*` (mandatory upload)** on the live web form.
- **Plan A (Today before 4:00 PM Bangladesh Time):** Secure formal engagement evidence (letter, MoU, or official correspondence at any government level — e.g., Kishoreganj TTC [BMET], DEMO Kishoreganj, Kishoreganj DC Office, BMET, BCC, or a2i), obtain Authorized Signer (VC/Registrar) and PI approval/signatures on Appendix E, combine Team CVs, and submit cleanly.
- **Plan B (Fallback if Doc 4 or Authorized Signer cannot be finalized today):**
  1. Do not submit an incomplete portal application (no revisions are permitted after submission).
  2. Immediately adopt `research-proposal/OpenSkill-VC_Research_Proposal.{html,pdf,docx}` as **Md. Sarafat Hossain's B.Sc. CSE Final Year Thesis / Project** under Dr. Md. Biplob Hossain.
  3. After AIT announces Bangladesh's selected lead university on **22 January 2027**, propose KiU as an **in-country collaborator** (explicitly permitted under AIT FAQ rules) and prepare for Bangladesh ICT Innovation Fund, UGC, or MOSIP Research Partner calls using a working prototype and formal BMET/Kishoreganj TTC MoU.
