# Call Transcript — Refill / Adherence

> **SYNTHETIC — workshop use only.** No real PII. All identifiers fabricated. Data aligned to 2018.

---

## Call metadata

| Field | Value |
|---|---|
| call_id | C100482 |
| datetime (start_ts) | 2018-08-14 10:12:37 ET |
| end_ts | 2018-08-14 10:21:02 ET |
| queue_id / queue_name | Q-PHARM-01 / Pharmacy |
| channel | phone |
| language | EN |
| agent_id | A-2241 |
| agent_name | Marisol Tan |
| agent_tier | 1 |
| member_id | M-0098231 |
| person_id | P-7741209 |
| wait_sec | 22 |
| talk_sec | 379 |
| hold_sec | 41 |
| acw_sec | 85 |
| reason_code | RX-REFILL (also tagged CLIN-ADHERENCE) |
| disposition_code | RES-FCR → REFILL-90 |
| fcr_flag | 1 |
| transferred_flag | 0 |
| escalated_flag | 0 |
| complaint_flag | 0 |
| linked outreach_id | O-55120 (campaign: adherence) |
| linked case_id | — (none; resolved first contact) |

---

## Dialogue

[system] IVR routed to Pharmacy queue on intent "refill." ANI matched member of record. Wait 22s.

**Agent:** Thank you for calling pharmacy member services, this is Marisol. Who do I have the pleasure of speaking with today?

**Member:** Hi, yeah, this is Robert. I'm calling because I went to pick up my, uh, my metformin and they told me I couldn't get it.

**Agent:** I'm sorry to hear that, Robert, let's get it sorted. Before I can pull up your account, I do need to verify a couple things for security. Can you give me your member ID, and your date of birth?

**Member:** Sure. Member ID is M as in Mary, zero zero nine eight two three one. Date of birth is March 2nd, 1951.

[verification] Member ID M-0098231 + DOB match. Identity verified. Account in good standing, active enrollment.

**Agent:** Perfect, you're verified, thank you. Okay, I've got your profile up. So you said the pharmacy turned you away on the metformin — did they give you a reason?

**Member:** Something about it being too soon, or it needs an approval? I didn't really follow it. The girl at the counter was kind of in a hurry.

**Agent:** No worries, let me look at the claim history. Give me just a second here.

[hold] Agent placed member on hold 41s to review pharmacy_claims.

[system] Last paid claim — NDC for metformin HCl 500mg, fill_date 2018-07-07, days_supply 30, quantity 60, formulary_tier 1, is_generic Y. Today is 2018-08-14 — that's 38 days since last fill on a 30-day supply.

**Agent:** Thanks for holding, Robert. So here's what's going on. Your last fill was on July 7th — that was a 30-day supply, so it would've run out around the 6th of August. You're picking up now on the 14th, so you actually went about eight days without it. That's why the system flagged it — but the good news is you're past the refill-too-soon window, so there's nothing blocking it.

**Member:** Oh. So I just... ran out and didn't notice?

**Agent:** It happens more than you'd think, honestly. Can I ask — is this the first time there's been a gap, or do you find yourself running short pretty often?

**Member:** Eh. I mean, sometimes. I take a few things and I lose track. My wife usually reminds me but she was out of town.

**Agent:** Got it, that's really helpful context. So here's what I'd suggest, and tell me if this works for you. Right now you're on a 30-day supply that you're refilling every month at the counter. I can switch you to a 90-day supply instead — three months at a time. Fewer trips, less chance of running out, and on a tier 1 generic like metformin your cost actually tends to be a little lower per month on the 90-day. Want me to set that up?

**Member:** Yeah, that — that's a lot easier actually. The 90-day, yes.

**Agent:** Great. And while I'm in here, I can also turn on auto-refill so the pharmacy starts processing it before you run out and gives you a reminder. That way you're not relying on remembering, or on your wife being in town.

**Member:** [laughs] Yeah, let's do that too.

[system] Agent initiated 90-day conversion on metformin HCl 500mg at preferred pharmacy (NPI on file). Auto-refill enrollment flag set. Refill request submitted; no PA required, tier 1 formulary.

**Agent:** Okay, I've pushed the 90-day refill through to your pharmacy — Maple Street location, is that still your preferred one?

**Member:** Yep, that's the one.

**Agent:** Perfect, that's where it's going. It should be ready for pickup later today, but I'd give them a couple hours. And I've enrolled you in auto-refill, so going forward they'll start it for you and send a text reminder. Now — I do want to mention one thing, and I'm not trying to lecture you, I promise.

**Member:** [laughs] Go ahead.

**Agent:** Metformin's for your diabetes, and with diabetes medications, staying consistent really matters — both for keeping your blood sugar steady and, on the plan side, it's one of the measures we track for quality of care. So the fewer gaps the better. The 90-day plus auto-refill should basically take care of it for you, but if you ever find yourself running short again, just call us — don't wait until the counter turns you away.

**Member:** No, that makes sense. I appreciate you explaining it. Last time I called about something it took forever, this was easy.

**Agent:** I'm really glad. Is there anything else I can help you with today, Robert?

**Member:** No, that's everything. Thank you.

**Agent:** You're very welcome. Take care, and enjoy the rest of your day.

[system] Call ended. ACW 85s for documentation and outreach disposition.

---

## Post-call agent notes

Member called re: metformin refill blocked at counter — actual cause was an 8-day adherence gap (last fill 2018-07-07, 30 DS; called 2018-08-14), not a true reject. No refill-too-soon edit in play. Member self-reports occasional missed refills, relies on spouse for reminders. Converted to 90-day supply at preferred pharmacy (Maple Street) and enrolled in auto-refill to close future gaps. Tier 1 generic, no PA, no cost issue. Reinforced diabetes adherence messaging. Resolved on this contact — no case opened, no follow-up needed. Tagging against active adherence outreach O-55120 as a successful conversion (NBA: 90-day fill, outcome = converted).

---

## QA annotation

**QA reviewer:** QA-Lopez · **Reviewed:** 2018-08-16 · **Score: 98 / 100**

- Verification completed correctly before account access (2 identifiers). ✔
- Correctly diagnosed root cause (adherence gap vs. system reject) rather than just re-pushing the fill. ✔
- Excellent next-best-action: 90-day conversion + auto-refill directly addresses the recurring-gap risk the member disclosed. ✔
- Adherence/Star messaging delivered in plain language, non-judgmental tone. ✔
- Minor: could have offered to verify the member's full med list for other gaps while in the account (-2). Coaching note, not a defect.
- No PHI handling issues. Disposition coding accurate.

---

## Structured outcome (written back to canon)

**contact_center.calls**
- call_id = C100482, member_id = M-0098231, person_id = P-7741209, agent_id = A-2241, queue_id = Q-PHARM-01
- channel = phone, language = EN
- wait_sec = 22, talk_sec = 379, hold_sec = 41, acw_sec = 85  (AHT = 505s)
- reason_code = RX-REFILL
- disposition_code = REFILL-90 (resolved-first-contact path; dispositions.resolved_yn = Y)
- fcr_flag = 1, transferred_flag = 0, escalated_flag = 0, complaint_flag = 0

**member_profile.outreach**
- outreach_id = O-55120, member_id = M-0098231, campaign = adherence
- nba = "90-day conversion + auto-refill enroll", attempt_no = 1, channel = phone
- outcome = converted, outreach_ts = 2018-08-14 10:20 ET

**Adherence signals (clinical join on person_id = P-7741209)**
- Drug class: Diabetes (Star measure, triple-weighted); metformin HCl 500mg, tier 1, generic
- Observed gap ≈ 8 days; PDC at risk pre-call, mitigated by 90-day fill + auto-refill
- Ontology signals: adherence gap · PDC · 90-day conversion (NBA outcome) · diabetes Star class · FCR · auto-refill enrollment
