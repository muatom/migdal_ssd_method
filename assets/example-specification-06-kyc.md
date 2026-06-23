# 06 · KYC Screening Questionnaire (שאלון היכרות פיננסית · KYC) — Specification

> **Owner:** Product Manager (מנהל המוצר). **Status:** 🟡 partial — flow, routing & field rules defined (2026-06-18).
> **Screens (under the `היכרות פיננסית` stage):**
> 1. **KYC questionnaire** — banner *"שאלות רגולטוריות כן / לא"*; **five yes/no questions** defaulting to **לא**.
> 2. **Source of funds** — *"מה מקור הכספים שיופקדו בחשבון?"*.
> 3. **Income level** — *"מהי רמת ההכנסה שלך?"*.
> **Routes to:** business field (`07`) or block (`14`); on success continues to bank-account & transfer-type (`08`).
> **Figma ref:** the KYC questionnaire board, then the source-of-funds board (**8** / `8א` expanded) and the income-level board (**9**).
> **Source:** `../../reference/flow-explanation-2026-06-18.md` · PM narrative 2026-06-18 · `../../../אפיק 1 — דרישה וקונטקסט מלא (ל-SDD).md` §7.6 (background).
>
> ✅ **Board number:** this KYC questionnaire is **board `6`** (the old **"5" clash** with the track-selection screen `05` was **resolved** by the studio, 2026-06-21; from here every later screen shifted +1). Still **identify the screen by content** (banner *"שאלות רגולטוריות כן / לא"*, the 5 yes/no questions, under the `היכרות פיננסית` stage) — the developer's Figma has no numbers.

## Overview
This spec covers the **`היכרות פיננסית` (KYC) stage** — the first regulatory screening, entered after the customer set the amount and chose tracks (`סכום ובחירת מסלולים`). The customer answers **five regulatory yes/no questions** (each defaulting to **לא**); on `המשך` their answers route them: all-No passes through, a business owner goes to the business-field screen (`07`), and any non-business "Yes" stops the digital flow at the block screen (`14`). Everyone who passes then picks a **source of funds** and an **income level**, after which the flow continues to bank-account and transfer-type details (`08`).

## 1. The problem (מה הבעיה)
The customer joining `קופת גמל להשקעה` must be screened for KYC/AML risk before money is deposited. Without a self-declaration stage: (a) a disqualifying customer (AML rejection, PEP, cross-border activity) could pass through the digital flow, and (b) the business cannot capture the **source of funds** and **income level** it is required to collect.

## 2. What the user wants (מה המשתמש רוצה)
To answer a short set of yes/no questions quickly and continue — with a sensible default (all "No") so a low-risk customer passes with minimal effort — while the business gets the answers it needs to route correctly and to collect the mandatory declarations.

## 3. User stories
- As a joining customer, I answer the **regulatory yes/no questions** (defaulting to "No") and continue.
- As a passing customer, I select my **source of funds** and my **income level** before moving on.
- As the business, I route a disqualifying customer **out of the digital flow**, a business owner to the **business-field** screen, and everyone who passes to the **source-of-funds + income** collection.

## 4. Requirements

**A. Questionnaire**
1. The stage is **`היכרות פיננסית`** (separate from track selection); banner *"שאלות רגולטוריות כן / לא"*.
2. **Five yes/no questions**, each **defaulting to "לא"** and editable; all are required (the default means every question is always answered — there is no "unanswered" state):
   1. **האם יש לך עסקים או מקורות הכנסה נוספים במדינות אחרות?**
   2. **האם גוף פיננסי דחה את פנייתך בשל איסור הלבנת הון?**
   3. **האם הנך בעל עסק?**
   4. **האם צפויות הפקדות מחו"ל?**
   5. **PEP** — *האם אתה או בן משפחתך (דרגה ראשונה / שניה) או שותף עסקי שלך, מכהנים/כיהנו בתפקיד ציבורי בכיר בארץ או בחו"ל ב-5 השנים האחרונות?*
3. On `המשך`, the answers route the customer — see the routing table in **§7**.

**B. Source of funds (board 9) — for everyone who passes**
4. Title *"מה מקור הכספים שיופקדו בחשבון?"* — a **single-select** tile picker (✅ confirmed): חסכונות, השקעות, כספי ביטוח, משכורת, קצבה, מכירת דירה, משכנתא, מענקים, ירושה, תרומות, חבר קיבוץ, הכנסה מעסק, **אחר** → required free-text *"שם המקור הכספי"*; with a **"הצג יותר/פחות"** expander.
5. **Mandatory** (✅ confirmed): the customer must select a source — and, if **אחר**, fill the free-text — to press `המשך`.

**C. Income level (board 10) — for everyone who passes**
6. Title *"מהי רמת ההכנסה שלך?"* — **three single-select** options: **עד 15,000 / 15,000–30,000 / מעל 30,000 ₪**.
7. **No default selection** (✅ confirmed): **`המשך` is disabled until the customer selects one** option.

**D. Scope**
8. **Source of funds (9) and income level (10) are collected from *everyone who passes*** — both the all-"No" path and the business-owner path (after `07`).
9. **Epic 1 = data collection only** — answers are recorded; there is **no live blocking RAM query** in the flow (the block on a non-business "Yes" is a flow rule, not a service verdict). See **§9**.

## 5. Edge cases
- **"בעל עסק" = Yes *and* any non-business question = Yes** → **block** (precedence: the non-business "Yes" wins; see §7).
- **Source of funds = "אחר"** with the free-text empty → cannot press `המשך`.
- **Source of funds** with no tile selected → cannot press `המשך` (mandatory).
- **Income level** with nothing selected (its default state) → cannot press `המשך`.
- A customer who selected **only business-owner = Yes** still must complete **source of funds + income** after `07`.

## 6. Acceptance criteria

**Routing (Given / When / Then):**
```
Given the questionnaire with all five answers at the default "לא"
When the customer presses "המשך"
Then they proceed to the source-of-funds screen (9)

Given only "האם הנך בעל עסק?" = "כן" (all other answers "לא")
When the customer presses "המשך"
Then they proceed to the business-field screen (8, `07`), then to source-of-funds (9) and income (10)

Given any non-business question (Q1, Q2, Q4, or Q5) = "כן"
When the customer presses "המשך"
Then they are sent to the block screen (7, `14`) and the digital process stops — even if "בעל עסק" is also "כן"
```

**Field rules (binary):**
- [ ] All five questions render with **default = "לא"** and are editable.
- [ ] Source of funds is **single-select** and **mandatory**; `המשך` is blocked until a source is chosen (and the free-text filled when **אחר**).
- [ ] Income level has **no default**; `המשך` is blocked until one of the three options is selected.
- [ ] Source of funds and income level are shown to **all** non-blocked customers.
- [ ] The source-of-funds label is **"מקור הכספים שיופקדו בחשבון"** (source of funds), not "source of income".

## 7. Flows
Default all answers = **No**, then on **`המשך`**:

| Answers | Route |
|---|---|
| **All "No"** | → **source of funds (9)** → **income level (10)** → continue |
| **"בעל עסק" = Yes** (and no other "Yes") | → **business field (8)** (`07`) → **source of funds (9)** → **income level (10)** → continue |
| **Any *non-business* question = Yes** (Q1/Q2/Q4/Q5) | → **block** (7, `14`): the digital process **stops**, user returns to the Migdal site |
| **"בעל עסק" = Yes *and* any non-business = Yes** | → **block** (precedence — the non-business "Yes" wins) |

## 8. UX
- **Questionnaire:** banner *"שאלות רגולטוריות כן / לא"*; five **כן/לא** toggles (default **לא**); `המשך`; stepper at `היכרות פיננסית`.
- **Source of funds (9 / `9א`):** title *"מה מקור הכספים שיופקדו בחשבון?"*; single-select tiles (+ **אחר** → *"שם המקור הכספי"*); **"הצג יותר/פחות"** expander; `המשך`.
- **Income level (10):** title *"מהי רמת ההכנסה שלך?"*; three radio options; `המשך`.

## 9. Open questions
- 🔴 **RAM service placement (for Rafi):** where does the **`ReceivingFormCheckService` (RAM)** service enter — every customer, or only certain answers? At the **end** of the flow? *(Epic 1 assumed collection-only; confirm.)*
- 🟡 **Source-of-funds final option list** — confirm the complete set of tiles.
- `[ASSUMPTION: each KYC question is mandatory and is satisfied by its default "No" — there is no "unanswered" state.]`
- `[ASSUMPTION: business-field (07) is single-select, consistent with source-of-funds (9) — confirmed for source-of-funds, inferred for business-field.]`
