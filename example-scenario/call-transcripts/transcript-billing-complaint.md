# Call Transcript — Billing Complaint / Escalation

> **SYNTHETIC — workshop use only.** No real PII. All identifiers fabricated. Data aligned to 2018.

---

## Call metadata

| Field | Value |
|---|---|
| call_id | C100955 |
| datetime (start_ts) | 2018-11-07 09:03:54 ET |
| end_ts | 2018-11-07 09:23:40 ET |
| queue_id / queue_name | Q-BILL-03 / Billing |
| channel | phone |
| language | EN |
| agent_id | A-1885 |
| agent_name | Priya Raman |
| agent_tier | 1 |
| member_id | M-0102994 |
| person_id | P-7762014 |
| wait_sec | 47 |
| talk_sec | 831 |
| hold_sec | 119 |
| acw_sec | 211 |
| reason_code | COST-GAP (also tagged BILL-DISPUTE, CMPLT) |
| disposition_code | CMPLT-CTM → ESC-SUP |
| fcr_flag | 0 |
| transferred_flag | 0 (supervisor conferenced in) |
| escalated_flag | 1 |
| complaint_flag | 1 |
| linked case_id | CS-45110 (type: complaint, status: open, ctm_flag: Y, escalation_tier: Supervisor) |
| linked outreach_id | — |

---

## Dialogue

[system] Routed to Billing queue, intent "billing / charged too much." Wait 47s.

**Agent:** Thank you for calling, this is Priya in billing. May I have your name?

**Member:** Yeah. I'm calling because I just got charged three hundred and forty dollars for a medication that used to cost me forty. Forty! This is absolutely ridiculous and somebody needs to explain it.

**Agent:** I completely understand why you'd be upset by that — that's a big jump, and I want to get to the bottom of it for you. I'm going to need to verify your account first so I can look at the actual claim. Can I get your member ID and date of birth?

**Member:** [sighs] Member ID is M zero one zero two nine nine four. Date of birth, June 9th, 1949.

[verification] M-0102994 + DOB verified. Active enrollment.

**Agent:** Thank you, you're verified. Let me pull up that claim right now. Bear with me one moment.

[hold] Hold 71s — agent reviews recent pharmacy_claim history and coverage phase.

[system] Claim under dispute: atorvastatin? No — branded maintenance drug, formulary_tier 3. Prior 2018 fills member cost ≈ $40 (INITIAL coverage phase). Disputed fill 2018-11-05: gross_cost high; coverage_phase = GAP. Member crossed into the Part D coverage gap ("donut hole") in late October based on cumulative spend. Cost-share change is a function of benefit phase, NOT a pricing error or a claim mistake.

**Agent:** Okay, thank you for holding. So I found the claim, and I can see exactly what happened — and I'll be honest with you, it's not an error, which I know isn't the answer you're hoping for, but let me explain it.

**Member:** Go ahead. Because forty to three hundred and forty makes no sense.

**Agent:** So your plan has different stages of coverage over the course of the year. Earlier this year you were in what's called the initial coverage stage, and that's where your share was around forty dollars. Based on the total drug spend on your account, in late October you crossed into what's called the coverage gap — some people call it the donut hole. In that stage, your share of the cost goes up until you reach the next threshold. That's why this fill came out so much higher.

**Member:** Nobody told me anything about a "gap." I didn't get a letter, I didn't get a call, nothing. I just got slapped with a bill at the pharmacy in front of everybody.

**Agent:** I hear you, and that's a completely fair thing to be upset about. The cost itself I can explain — but you're raising a different and important point, which is whether you were properly notified that you were approaching the gap. That's exactly the kind of thing you have every right to raise formally.

**Member:** Then I want to file a complaint. A real one, not just "noted."

**Agent:** Absolutely, and I'm going to do that for you right now — a formal complaint, properly logged, not just a note on the call. I want to make sure I capture your concern accurately. Is it fair to say the complaint is two parts: one, the size of the cost increase, and two — and this is the bigger one — that you feel you weren't notified before you entered the coverage gap?

**Member:** Yes. The not-being-told part. If I'd known I would've planned for it, maybe asked my doctor about a cheaper option. I had no chance.

**Agent:** That's exactly how I'll document it. And I want to be transparent with you about what happens next, because this is important. Because your complaint involves a cost-share notification concern, it falls into a category that can be reportable to CMS — that's the federal Medicare agency that oversees the plan. So I'm not just logging it internally; I'm entering it into our formal complaint tracking module, and I'm escalating it to a supervisor for review so it gets the right level of attention and the clock starts on a proper response.

**Member:** CMS. Okay. So this actually goes somewhere.

**Agent:** It does. It's tracked, it has a reference number, and there are timelines attached to how we have to respond to you. Let me get the complaint entered and pull my supervisor in — I'd rather have them on the line with you directly than just hand this off behind the scenes. Give me just a moment.

[hold] Hold 48s — agent enters complaint in CTM module, sets CMS-reportable flag, requests supervisor.

[system] Complaint logged in Complaint Tracking Module (CTM). case CS-45110 created — type=complaint, ctm_flag=Y, priority=High, reason=COST-GAP/BILL-DISPUTE, complaint nature = "alleged failure to notify of coverage-gap cost-share change." Cost-share itself confirmed correct per benefit design (no claim adjustment warranted). Supervisor conference requested.

[transfer] Supervisor S-0420 (Naomi Welsh, tier=supervisor) conferenced onto the call. Priya briefed: confirmed gap entry, member's notification complaint, CTM logged as CMS-reportable, no billing error.

**Supervisor:** Hi, this is Naomi, I'm a supervisor here in member services. Priya's filled me in. First, I'm sorry about the experience at the pharmacy — being surprised by a cost like that is exactly what we don't want. I want you to know I've reviewed what she logged and I'm taking your notification concern seriously.

**Member:** Thank you. At least somebody's listening.

**Supervisor:** We are. Here's what I can commit to: your complaint is recorded with reference CS-45110, it's flagged for the CMS-reportable review track, and because of that there's a defined timeline for us to investigate the notification question and get back to you in writing. The cost-share amount on this particular fill is consistent with the coverage gap, so I can't reverse that charge today — I won't pretend otherwise. But the notification issue is a separate matter and that's what's under review.

**Member:** And what about going forward? Am I just stuck paying three forty every month now?

**Supervisor:** Not necessarily, and I'm glad you asked. There may be lower-cost alternatives in the same drug class, and there's a possibility you qualify for additional assistance — I'm going to have a care team member reach out to walk through options with you, separate from this complaint. I'll note that on the case as well.

**Member:** Okay. Okay, that's — that's better than what I expected when I called.

**Supervisor:** I appreciate your patience, and again, I'm sorry it took a frustrating bill to get here. You'll get your written response on the complaint, and someone will reach out about cost options. Priya, anything to add before we close?

**Agent:** Just the reference number again for you — CS-45110. Please keep that. And if you don't hear back within the timeline on your letter, call us and reference it directly.

**Member:** Got it. Thank you both.

**Supervisor:** Take care.

[system] Call concluded. case CS-45110 open, escalation_tier = Supervisor, CTM/CMS-reportable flagged. ACW 211s — extended for CTM documentation and supervisor case notes.

---

## Post-call agent notes

Member disputed $340 charge on a tier-3 maintenance drug vs. ~$40 earlier in year. Reviewed claims: member crossed into Part D coverage gap (donut hole) in late Oct on cumulative spend; disputed fill (2018-11-05) priced in GAP coverage_phase. Cost-share is CORRECT per benefit design — no adjustment warranted, no claim error. However, member alleges no advance notification of approaching the gap. Logged FORMAL complaint in CTM, flagged CMS-reportable (cost-share notification category). Created case CS-45110 (complaint, High, ctm_flag=Y). Escalated to and conferenced supervisor S-0420 (Naomi Welsh) onto live call — supervisor confirmed handling, set written-response expectation on the notification review, declined charge reversal (correct per design), and committed to care-team outreach re: lower-cost alternatives / assistance eligibility. NOT FCR — complaint requires investigation + written response. Member de-escalated and satisfied with path.

---

## QA annotation

**QA reviewer:** QA-Brennan · **Reviewed:** 2018-11-09 · **Score: 100 / 100 (exemplar — flagged for calibration library)**

- Identity verified before any account/claim disclosure. ✔
- Accurately diagnosed coverage-gap cost-share vs. billing error; explained "donut hole" in plain language. ✔
- Critical: correctly separated the *cost-share* (correct, non-disputable) from the *notification* concern (legitimate complaint) — did not conflate them. ✔
- Recognized CMS-reportable category and logged in CTM rather than informal note. ✔
- Escalated to supervisor and used a live conference rather than blind hand-off — strong CMS/grievance handling. ✔
- Supervisor set honest expectations (no reversal) while offering forward path (care-team outreach). ✔
- Empathy maintained throughout a hot open; member de-escalated. ✔
- No PHI issues. Disposition/complaint/escalation coding fully accurate.

---

## Structured outcome (written back to canon)

**contact_center.calls**
- call_id = C100955, member_id = M-0102994, person_id = P-7762014, agent_id = A-1885, queue_id = Q-BILL-03
- channel = phone, language = EN
- wait_sec = 47, talk_sec = 831, hold_sec = 119, acw_sec = 211  (AHT = 1161s)
- reason_code = COST-GAP  (secondary: BILL-DISPUTE, CMPLT)
- disposition_code = CMPLT-CTM → ESC-SUP
- fcr_flag = 0, transferred_flag = 0 (supervisor conferenced, not transferred), escalated_flag = 1, complaint_flag = 1

**member_profile.case**
- case_id = CS-45110, member_id = M-0102994, type = complaint, status = open, priority = High
- opened_ts = 2018-11-07 09:21 ET, closed_ts = NULL
- escalation_tier = Supervisor, owner_agent_id = S-0420 (Naomi Welsh, supervisor), ctm_flag = Y

**Billing / coverage signals (join on person_id = P-7762014)**
- Disputed claim fill_date 2018-11-05, formulary_tier 3, coverage_phase = GAP; prior 2018 fills coverage_phase = INITIAL
- Cost-share change driven by benefit phase (correct, no adjustment); complaint = alleged notification failure
- Complaint Rate contribution: +1 CTM complaint (CMS-reportable track)
- Ontology signals: coverage gap (donut hole) · coverage_phase · cost share · complaint · CTM / CMS-reportable · escalation tier (Supervisor) · grievance pathway · care-team outreach referral
