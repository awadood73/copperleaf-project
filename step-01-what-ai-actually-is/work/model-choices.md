# Step 01 model choices

Date: 1 January 2027

## Models and effort settings my app shows today

- Models: Opus 5.6, Sonnet 5.6, Sonnet 5.5, Haiku 5.5
- Effort settings: Low, Medium, High, Extra, Max

## My pick for each job

| Job | Model and effort | Why |
|---|---|---|
| Matching payments | Sonnet 5.5, Medium | Matching a payment to the wrong invoice can create financial, operational and customer relationship problems. It is particularly important when using AI to automate payment reconciliation. |
| Month-end report | Sonnet 5.5, Medium | The month-end report is relied upon by several stakeholders because it provides an overview of the organisation's financial position, outstanding payments and performance. |
| Drafting a reminder | Haiku 5.5, Low | Haiku 5.5 is sufficient because drafting a reminder involves simple, routine wording, and a finance team member reviews it before sending, so a more expensive model is unnecessary. |
| Summarising a customer email | Haiku 5.5, Low | Haiku 5.5 is sufficient because summarising a customer email mainly involves extracting key points and actions, and the team member checks the summary against the original email before acting on it. |
| Decision note for Amira | Opus 5.6, Medium | Opus 5.6 on Medium is justified because Amira's decision note requires careful reasoning, weighing risks and comparing options, but human review before the final decision makes High, Extra or Max unnecessary. |

**How I choose:** When I need more accuracy in calculations and data based reports for decision making I would prefer higher model. For writeups and easier tasks lower models

## Tested

The same Harbourline question, run three times (rows 14 to 16 of field-notes.md).

| Setting | Time | Right? | Sections right? | What it left out or added |
|---|---|---|---|---|
| Haiku 5.5, Low (row 14) | 5 seconds | Yes it is right | Yes, all 6 quotes match the policy | Left out: telling the Owner when the limit is above 10,000.<br>Added: the email's payment plan, sections 2.1 and 3.5, and more than three lines |
| Opus 5.6, Medium (row 15) | 10 seconds | Yes | Yes, all 4 quotes match the policy | Left out: the trigger for a balance more than 10 percent over the limit.<br>Added: names from the policy, and a date check using the email |
| Haiku 5.5, Low (row 16) | 5 seconds | It matches the overall context | Yes, all 3 quotes match the policy, but 4.3 is missing | Left out: the 10 percent trigger, the Credit Controller's proposal, telling the Owner, and that clearing the debt also lifts a hold.<br>Changed: "more than 60 days" to "60+" |

Notes: field-notes.md calls the Haiku effort "lowest" in row 14 and "extended" in row 16; both mean Low. All three runs were in the same chat, so the later two may have seen earlier answers.

**Which jobs is the cheaper setting (Haiku 5.5, Low) good enough for?** Drafting a reminder and summarising a customer email

**What would always picking the strongest cost Copperleaf?** If Copperleaf always selects the strongest Claude model, the impact should be assessed in terms of total organisational cost, not just API or subscription expenditure.

The strongest model may deliver better reasoning, but using it for every task can create unnecessary costs in several areas. Equally, using a cheaper model can create hidden costs if it produces errors that require human correction.
