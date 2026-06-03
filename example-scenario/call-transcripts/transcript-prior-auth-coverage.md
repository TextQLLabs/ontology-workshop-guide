# Call Transcript — Coverage / Prior Authorization

> **SYNTHETIC — workshop use only.** No real PII. All identifiers fabricated. Data aligned to 2018.

---

## Call metadata

| Field | Value |
|---|---|
| call_id | C100731 |
| datetime (start_ts) | 2018-09-26 14:38:11 ET |
| end_ts | 2018-09-26 14:54:49 ET |
| queue_id / queue_name | Q-COV-02 / Coverage |
| channel | phone |
| language | EN |
| agent_id | A-3107 |
| agent_name | Devon Pierce |
| agent_tier | 1 |
| member_id | M-0114870 |
| person_id | P-7813355 |
| wait_sec | 64 |
| talk_sec | 712 |
| hold_sec | 138 |
| acw_sec | 156 |
| reason_code | RX-PA (also tagged COV-DENIED) |
| disposition_code | PA-SUBMIT → ESC-T2 |
| fcr_flag | 0 |
| transferred_flag | 1 |
| escalated_flag | 1 |
| complaint_flag | 0 |
| linked case_id | CS-44021 (type: coverage, status: open, escalation_tier: Tier2) |
| linked outreach_id | — |

---

## Dialogue

[system] Routed to Coverage queue, intent "not covered / rejected at pharmacy." Wait 64s (above 30s SL target).

**Agent:** Thanks for your patience on the hold, this is Devon in coverage services. Could I get your name?

**Member:** Yes, hi. Carla. My doctor put me on Ozempic and I went to fill it and the pharmacy just said it's not covered. I don't understand, I've been on this plan for years.

**Agent:** I hear you, Carla, that's frustrating, especially when your doctor prescribed it. Let me dig in and figure out exactly what's happening. First I'll need to verify your identity — your member ID and date of birth, please?

**Member:** Member ID is M zero one one four eight seven zero. Birthday is November 18th, 1962.

[verification] M-0114870 + DOB verified. Active enrollment, contract on file.

**Agent:** Got you verified, thank you. Okay, let me pull up the claim that rejected and your formulary. One moment.

[hold] Hold 92s while agent reviews rejected claim + formulary status.

[system] Rejected claim: semaglutide (Ozempic) 1mg pen. Formulary status: ON formulary, formulary_tier 3, flagged "PA REQUIRED — step/clinical criteria." Reject code = prior authorization required (not a true non-coverage / not an exclusion).

**Agent:** Okay, thanks for holding. So here's the thing — and this is actually better news than "not covered." Ozempic is on your plan's formulary, it's a tier 3 drug. The reason it rejected isn't that the plan won't cover it — it's that it requires a prior authorization. That means before the plan pays, your prescriber has to submit some clinical information so we can confirm the criteria are met.

**Member:** What kind of criteria? I have diabetes, that's why he prescribed it.

**Agent:** That's exactly the kind of thing they'll be looking at — diagnosis, and usually whether you've tried certain other medications first, that sort of step. To be clear, I'm in coverage, I'm not the one who makes the clinical decision — but I can tell you what needs to happen and get the ball rolling.

**Member:** Okay. So what do I do? Because I'm supposed to start this week.

**Agent:** Totally understand the urgency. The PA has to come from your prescriber's office — they submit it to us. What I can do right now is flag your prescriber for the PA submission on our end, which sends them the form and the criteria checklist so they know exactly what we need. That usually speeds it up versus them figuring it out cold.

**Member:** Can't you just approve it? I'm literally telling you I have diabetes.

**Agent:** I wish I could, and I believe you — but the approval has to go through clinical review, I genuinely don't have the authority to waive the PA from this seat. What I can do is make sure it's submitted correctly and fast-tracked. Let me get a case opened for you so this is tracked and somebody owns it.

**Member:** Fine. How long is this going to take?

**Agent:** Once your prescriber submits a complete PA, a standard decision is generally within a few business days. If your doctor marks it urgent because you need to start treatment, there's an expedited timeline that's faster. I'd recommend asking the office to flag it as expedited given you're supposed to start this week.

**Member:** And if they say no?

**Agent:** If the PA is denied, you're not out of options. You'd have appeal rights — that goes through our Grievance and Appeals process, and your doctor can also request a coverage determination with additional clinical justification. I'll make sure all of that is noted on your case so if it comes to that, you're not starting from scratch.

**Member:** Okay. I just don't want to be stuck paying out of pocket for this, it's expensive.

**Agent:** Completely understand, and that's the right instinct — please don't pay cash for it before the PA is decided if you can avoid it, because that can complicate reimbursement. Let me set everything up. Give me a moment to open the case and route the PA flag.

[hold] Hold 46s — opening case, flagging prescriber for PA, attaching reject detail.

[system] Case CS-44021 opened — type=coverage, priority=High, reason=RX-PA/COV-DENIED. Prescriber flagged for PA submission (prescriber_npi from rejected claim). Expedited-eligible note attached. Coverage Tier-1 cannot finalize PA logistics → routing to Tier-2 coverage specialist for prescriber outreach + decision tracking.

**Agent:** Okay Carla, here's where we are. I've opened a case — your reference number is CS-44021, I'll repeat that: C-S-4-4-0-2-1. I've flagged your prescriber's office to submit the prior authorization, with the criteria they need. Because this needs active follow-through with your doctor's office and decision tracking, I'm going to escalate it to one of our Tier 2 coverage specialists who handles PAs day in and day out — they'll own the case and keep it moving.

**Member:** So I have to explain all this again to another person?

**Agent:** No — and I'm glad you asked. Everything we just talked about is documented on the case, including the urgency and the expedited note. The specialist picks up right where we are. I'm going to do a warm transfer so I can hand off the context directly, rather than just dumping you in another queue.

**Member:** Okay, that's — okay, thank you. I appreciate you not just telling me "it's not covered, bye."

**Agent:** Of course. One more thing before I transfer — call your doctor's office today and let them know a PA's been requested and to mark it expedited. The faster they submit, the faster you get a decision. Anything else I can answer before I hand you over?

**Member:** No, I think I've got it. Thank you, Devon.

**Agent:** You're welcome, Carla. Stay on the line, I'm connecting you to the Tier 2 specialist now and I'll brief them first.

[transfer] Warm transfer to Tier-2 Coverage (queue Q-COV-T2). Agent A-3107 briefed receiving specialist on CS-44021: Ozempic PA, expedited-eligible, prescriber flagged, member needs to start this week, appeal rights explained.

[system] Call concluded on A-3107 segment at handoff. Case CS-44021 remains open, escalation_tier = Tier2.

---

## Post-call agent notes

Member called believing Ozempic (semaglutide) was non-covered after pharmacy reject. Reviewed claim + formulary: drug IS on formulary, tier 3, reject reason = PA REQUIRED — not an exclusion. Explained PA process and that clinical review (not coverage seat) makes the determination; declined member's request to waive PA as out of scope. Flagged prescriber (NPI from rejected claim) for PA submission with criteria checklist; advised member to have prescriber mark expedited given treatment start this week. Explained downstream appeal rights via G&A if denied. Opened case CS-44021 (coverage, High priority). Could not resolve first contact — PA logistics + decision tracking require Tier-2 ownership. Warm-transferred to Tier-2 Coverage with full context. NOT FCR. No complaint raised; member satisfied with handling.

---

## QA annotation

**QA reviewer:** QA-Okafor · **Reviewed:** 2018-09-28 · **Score: 95 / 100**

- Identity verified before disclosure. ✔
- Strong reframe: distinguished "not covered" from "PA required" — corrected member's misunderstanding accurately. ✔
- Set scope boundaries appropriately (no authority to waive PA) without sounding dismissive. ✔
- Proactively explained appeal/G&A rights and warned against paying cash pre-decision — excellent compliance instinct. ✔
- Warm transfer with verbal brief; avoided forcing member to repeat. ✔
- Improvement: wait time 64s exceeded 30s service-level target (queue staffing issue, not agent). Hold time slightly high at 138s total; could have set a clearer time expectation before the second hold (-5).
- Disposition/escalation coding correct. No PHI issues.

---

## Structured outcome (written back to canon)

**contact_center.calls**
- call_id = C100731, member_id = M-0114870, person_id = P-7813355, agent_id = A-3107, queue_id = Q-COV-02
- channel = phone, language = EN
- wait_sec = 64, talk_sec = 712, hold_sec = 138, acw_sec = 156  (AHT = 1006s)
- reason_code = RX-PA  (secondary: COV-DENIED)
- disposition_code = PA-SUBMIT → ESC-T2
- fcr_flag = 0, transferred_flag = 1, escalated_flag = 1, complaint_flag = 0

**member_profile.case**
- case_id = CS-44021, member_id = M-0114870, type = coverage, status = open, priority = High
- opened_ts = 2018-09-26 14:53 ET, closed_ts = NULL
- escalation_tier = Tier2, owner_agent_id = (Tier-2 Coverage, reassigned at transfer), ctm_flag = 0

**Coverage / clinical signals (join on person_id = P-7813355)**
- Drug: semaglutide (Ozempic) 1mg, formulary_tier 3, ON formulary, PA REQUIRED
- Reject reason = prior authorization (not exclusion); prescriber_npi flagged for PA submission
- Ontology signals: formulary tier · prior authorization · clinical criteria · coverage determination · appeal / grievance (G&A) · case · escalation Tier1→Tier2 · expedited timeline
