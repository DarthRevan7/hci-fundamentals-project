# 01WMR – HCI Fundamentals (2026/2027)

## Step-by-Step – *"Your neighbourhood, one step at a time"*

Step-by-Step is a smartphone app for pensioners. Retirees can join short drop-in walks near home, exchange skills with university students (e.g., teaching fresh pasta in return for help with video calls) and organise group day trips to places that are hard to reach without a car. Students use the same app to browse the retirees' offers and send requests.

**Group "Stars":** Zarina Saden (s357940), Taha Shahid (sXXXXXX), Tommaso Mancuso (sXXXXXX), Melissa Massarenti (sXXXXXX)

---

## Table of Contents

1. [Heuristic Evaluation – Violations](#1-heuristic-evaluation--violations)
2. [Selected Paper Prototype](#2-selected-paper-prototype)
3. [Interactive Prototype (Figma)](#3-interactive-prototype-figma)
4. [Plan for the Hi-Fi Prototype](#4-plan-for-the-hi-fi-prototype)
5. [Additional Material](#5-additional-material)

---

## 1. Heuristic Evaluation – Violations

We built two paper prototypes for the same three tasks:

- **Prototype 1 (P1) – Classic smartphone app (touch)**
- **Prototype 2 (P2) – Smartphone app + voice:** the same app, usable both by touch and through a voice assistant ("Step")

**Tasks:**

- **T1** – Join a micro walk
- **T2** – Exchange a skill with a student, as the retiree and as the student
- **T3** – Plan a group day trip and invite friends

**Evaluators:**

| | Evaluator | Prototype | Violations reported |
|---|-----------|:---------:|:-------------------:|
| E1 | Ali Manavi (s359254, group "Happy Path") | P1 | 23 |
| E2 | Marco Oliviero (s361264) | P2 | 23 |
| E3 | _Name Surname (sXXXXXX)_ | P2 | 16 |

### 1.1 Merged list of violations

The 62 reported violations were merged into **53 unique violations**. The *Prototype* column shows where it occurs, and *Reported by* lists every evaluator who found it.

- When evaluators gave different severities, we kept the highest.
- A violation linked to two heuristics is listed under the first one.

**Severity (Nielsen):** 0 = not a problem · 1 = cosmetic · 2 = minor · 3 = major · 4 = catastrophe

| ID | Heuristic | Prototype | Where | Violation | Sev. | Reported by |
|----|-----------|:---------:|-------|-----------|:----:|:-----------:|
| V01 | H1 Visibility of system status | P1 | T2 – "I can teach / I need help" toggle, student filter chips | Nothing shows which toggle half or which filter chip is selected. | 2 | E1 |
| V02 | H1 | P1 | T2 – Waiting for reply (student) | The screen shows "Waiting for Anna" and "See Anna's reply" together, so the status contradicts itself. | 2 | E1 |
| V03 | H1 | P2 | T3 – Outing details | The outing is "confirmed when 5 join", but there is no deadline and nothing says what happens if not enough people join. | 3 | E3 |
| V04 | H1 | P2 | T2 – Request sent | It's unclear how and when the user will be told about the reply ("Email or SMS" and "In-app notification" look like choices). | 2 | E3 |
| V05 | H1 | P2 | Voice screens – microphone | Nothing shows whether the system is listening. | 3 | E2 |
| V06 | H2 Match with the real world | P1 | T1 – Walk Details | "Read it to me" and "Hold phone to your ear to hear" are two audio options, and nothing explains how they differ. | 1 | E1 |
| V07 | H2 | P1 | T1 – Finished, "Your experience" | Five small, similar faces with no labels and no question, so the user can't tell what is being rated. | 2 | E1 |
| V08 | H2 | P2 | T1 – You're in, "Show me the way" | It's unclear whether the button shows the walk route or the way to the meeting point. | 2 | E2 |
| V09 | H2 | P2 | T1 – Walk completed, "Next – Swap a skill" | The button has two meanings, and it's unclear why skill swapping appears after a walk. | 2 | E2 |
| V10 | H2, H5 | P1 + P2 | T2 – Request accepted / confirmed, "We've met – confirm" | The label doesn't say what the button does, and the button is active before the meeting has happened. | 3 | E1, E2 |
| V11 | H2 | P2 | T2 – Request detail, "Send yes to Maria" | The label is mechanical and unnatural. | 2 | E2 |
| V12 | H2 | P2 | T1 – Check in, "Check in – Say hello to the organizer" | The label mixes a system action with a social action. Does tapping notify the organiser? | 2 | E3 |
| V13 | H3 User control and freedom, H4 | P1 + P2 | All flows | Global navigation isn't persistent. The bottom bar appears on the first screens and then disappears (P1, P2), and in P2 many screens have no Back button and no menu either. | 4 | E1, E2 |
| V14 | H3 | P1 | T2 – Request accepted (pensioner) | An accepted exchange can't be cancelled or moved. | 2 | E1 |
| V15 | H3 | P1 | T3 – Trip confirmed | A confirmed trip can't be edited or cancelled. | 2 | E1 |
| V16 | H3 | P1 + P2 | Voice search (P1 T3), all voice screens (P2) | A misunderstood command can't be undone, corrected or retried, and there's no consistent way back. | 3 | E1, E3 |
| V17 | H3 | P2 | Global – personal pace | The pace is filled in automatically from the profile and can't be changed for a single walk. | 2 | E2 |
| V18 | H3 | P2 | T2 – Send message / Decline request | Only predefined messages are available, with no free text. | 2 | E2 |
| V19 | H3 | P2 | T3 – On the trip | Location sharing starts without consent and can't be paused without ending the trip. | 3 | E3 |
| V20 | H4 Consistency and standards | P1 | T1 – Home card vs Walk Details | The same data has different labels: "Start / Distance" vs "Starts / Length". | 1 | E1 |
| V21 | H4 | P1 | T1 – Getting there | Three check-in methods appear on one screen (button, phone buzz, tap phone with organiser). | 2 | E1 |
| V22 | H4 | P1 | T1 – Joined → Checked in | There's no way to contact the organiser or the group, while the skill exchange flow has message and call buttons. | 2 | E1 |
| V23 | H4 | P1 | T2 – Retiree skills vs student filters | Retirees and students use different skill categories (Knitting vs Stories), so some offers never match. | 2 | E1 |
| V24 | H4 | P2 | T1 – Propose a walk, "Popular places" | The popular places look like a list of selectable items instead of a standard picker. | 2 | E2 |
| V25 | H4 | P2 | Help & Safety | "Emergency" and "Trusted contact" appear twice: once as unclear items, then again as buttons. | 3 | E2 |
| V26 | H4 | P2 | T3 – Group outings, "Minibus" | Transport information is drawn like a button. | 2 | E2 |
| V27 | H4 | P2 | T3 – Suggest a new place | The place is a free text box instead of a map picker. | 3 | E2 |
| V28 | H4 | P2 | T3 – Suggest a new place, "Send suggestion" | "Send" suggests messaging someone, but here it publishes the suggestion. | 1 | E2 |
| V29 | H4 | P2 | Many screens, "Call …" | Calls start from a text button instead of the usual phone icon next to the contact. | 1 | E2 |
| V30 | H4 | P2 | Voice screens | The microphone button is at the top instead of the usual bottom position. | 1 | E2 |
| V31 | H4 | P2 | Menu, "Switch to voice" | Switching modality is a menu item that navigates away instead of a toggle. | 3 | E2 |
| V32 | H4 | P2 | T1 / T3 safety button vs T2 skill exchange | "I need help" means "emergency" in walks but "I want to learn" in skill exchange. There are also several variants (Help, I'm lost – help, Emergency help). | 3 | E3 |
| V33 | H4 | P2 | Bottom bar and screen titles | The same features have different names (TRIPS / Group outings / Outing, SKILLS / Learn / Meetings), and the bottom bar changes with the role. | 2 | E3 |
| V34 | H4 | P2 | T1 – Propose a walk / Walk published | The time picker uses AM/PM, while the rest of the app uses the 24-hour clock ("Tomorrow 10:00" is ambiguous). | 4 | E3 |
| V35 | H4 | P2 | Walk completed / Outing completed | Three rating options aren't enough compared with the usual rating scales. | 1 | E2 |
| V36 | H5 Error prevention | P1 + P2 | T1 – "End my walk" / "Finish walk", T3 – "End trip" | One tap ends the activity, with no confirmation, and the button sits next to the help button. | 3 | E1, E2, E3 |
| V37 | H5 | P2 | T3 – Outing details (touch), "Say: Cancel outing" (voice) | Cancelling the outing for the whole group has no confirmation. | 3 | E2, E3 |
| V38 | H5 | P1 | Home – "Shake phone to find a walk" | The shake shortcut is easy to trigger by accident, has no confirmation and can't be turned off. | 2 | E1 |
| V39 | H5 | P1 | T2 – Request sent, "Withdraw request" | Withdraw is small plain text with no confirmation. | 1 | E1 |
| V40 | H5 | P2 | Help & Safety – "Call 112", "Call my contact" | One tap starts an (emergency) call. | 2 | E3 |
| V41 | H6 Recognition rather than recall | P1 | Home – bottom bar | The icons (home, calendar, mic) have no labels. | 2 | E1 |
| V42 | H6 | P2 | Global navigation | "My plans" can only be reached from some confirmation screens. It isn't in the bottom bar. | 3 | E3 |
| V43 | H7 Flexibility and efficiency | P1 | T2 – Send a request, "Where? Type it in" | The meeting place must be typed, while every other choice is a tap. | 2 | E1 |
| V44 | H7 | P2 | T3 – Invite friends (touch) | Friends must be selected one by one, with no "select all" / "whole group" (which the voice modality has). | 2 | E2, E3 |
| V45 | H8 Aesthetic and minimalist design | P1 | Home | The screen is crowded with many tap areas close together, so the main action gets lost. | 2 | E1 |
| V46 | H8 | P2 | Voice screens | The transcript, live captions, several "Say:" prompts and the map/cards all appear at once: too much text. | 2 | E2 |
| V47 | H8 | P2 | T1 – You're in | "Show me the way", "Cancel my spot" and "Home" have the same weight, and the destructive one is in the middle. | 2 | E3 |
| V48 | H9 Error recovery | P1 | T2, T3 | No error states: voice not understood, no trip found, request declined. | 2 | E1 |
| V49 | H10 Help and documentation, HN | P1 + P2 | T2 – whole skill exchange flow | There's no explanation of how an exchange works and no safety features (tips, report/block, sharing the meeting with a trusted contact), although strangers meet in person. | 3 | E1, E3 |
| V50 | H10 | P2 | Whole app | No onboarding. Pace levels, badges, phone bumping and disclaimers are never explained. | 4 | E3 |
| V51 | H10 | P2 | Voice screens, "Say: …" suggestions | Nothing says that the "Say:" suggestions can also be tapped. | 1 | E2 |
| V52 | Non-heuristic | P1 | T2 – pensioner vs student screens | Names and dates don't match between screens (Taha vs "Call Luca", 11 Nov vs Thu 12). | 1 | E1 |
| V53 | Non-heuristic (privacy/safety) | P1 | T2 – Offer details (student) | The retiree's home address is visible to every student before she accepts any request. | 3 | E1 |

### 1.2 Summary

**Number of merged violations per heuristic** (a violation found in both prototypes is counted in both columns):

| Heuristic | P1 | P2 | Total (merged) |
|-----------|:--:|:--:|:--------------:|
| H1 Visibility of system status | 2 | 3 | 5 |
| H2 Match with the real world | 3 | 5 | 7 |
| H3 User control and freedom | 4 | 5 | 7 |
| H4 Consistency and standards | 4 | 12 | 16 |
| H5 Error prevention | 3 | 3 | 5 |
| H6 Recognition rather than recall | 1 | 1 | 2 |
| H7 Flexibility and efficiency of use | 1 | 1 | 2 |
| H8 Aesthetic and minimalist design | 1 | 2 | 3 |
| H9 Error recognition and recovery | 1 | 0 | 1 |
| H10 Help and documentation | 1 | 3 | 3 |
| Non-heuristic | 2 | 0 | 2 |
| **Total** | **23** | **35** | **53** |

**Severity as rated by each evaluator** (before merging):

| | E1 (P1) | E2 (P2) | E3 (P2) |
|---|:---:|:---:|:---:|
| 4 – Catastrophe | 0 | 1 | 2 |
| 3 – Major | 1 | 8 | 8 |
| 2 – Minor | 18 | 10 | 6 |
| 1 – Cosmetic | 4 | 4 | 0 |

**Main themes:**

1. **Navigation and control:** the bottom bar, Back button and menu disappear inside flows, and walks, exchanges and trips can't be changed or cancelled once set (V13–V15, V42).
2. **Consistency:** labels, feature names, skill categories, time formats and check-in methods change between screens (V20–V34). This is by far P2's biggest category.
3. **Accidental and destructive actions:** "End walk", "End trip", "Cancel outing", "Withdraw" and emergency calls have no confirmation (V36–V40).
4. **Safety and guidance:** the home address is exposed, the skill exchange has no safety features and there is no onboarding (V49, V50, V53).
5. **Voice-specific problems (P2):** no listening indicator, no way to correct a misheard command, cluttered screens, and an unclear modality switch (V05, V16, V30, V31, V46, V51).

---

## 2. Selected Paper Prototype

**Selected: Prototype 1 – Classic smartphone app (touch).** Prototype 2 is dropped, along with the voice modality. Some of P2's **touch** features are moved into P1 (see 2.2).

### 2.1 Why we chose it

- **Fewer serious problems.** P1's evaluator rated only 1 violation out of 23 as major and none as catastrophic. P2's two evaluators rated 9 of 23 and 10 of 16 as major or catastrophic.
- **Voice added problems instead of solving them.** Six violations exist only because of the voice modality (V05, V16, V30, V31, V46, V51). Speech recognition errors are frequent, recovering from them is hard for older users, and voice is awkward outdoors and in public places, which is exactly where walks and trips happen.
- **Two modalities doubled the consistency problems.** Keeping touch and voice aligned (same shortcuts, same names, same navigation) caused many of P2's H4 violations (V31, V33, V44).
- **P1's problems are easy to fix.** Most are minor (severity 2) and come down to missing buttons, labels or confirmations. Fixing them doesn't change the structure of the app.
- **Pensioners already know touch.** Our needfinding showed that our users already use smartphones for messaging and video calls. Large labelled buttons are more predictable for them than speaking to the phone.

### 2.2 Features moved from Prototype 2

P2's touch screens already contained solutions to several of P1's violations. We move these features into the hi-fi prototype, and we fix the violations that the evaluators found in them:

| Feature from P2 (touch) | How we integrate it into P1 | Fixes |
|-------------------------|-----------------------------|-------|
| **"Who's coming" + "Call organiser"** in the walk flow | Add an organiser row (phone icon) to the Joined / Getting there / Checked in screens. It also offers quick messages ("I'm running late", "I can't find the group") plus "Write your own". | V22, V18, V29 |
| **Cancel with "Are you sure?"** ("Cancel my spot", "Cancel exchange") | Use one confirmation dialog for every destructive action. Add "Change or cancel" to accepted exchanges and confirmed trips. | V14, V15, V36, V37, V39 |
| **Help & Safety page** | Becomes a "Safety" tab with one emergency button, one trusted-contact button (each with a short confirmation) and safety tips for skill exchanges. | V25, V40, V49 |
| **My plans** (all walks, meetings and outings) | Becomes a tab in the bottom bar. | V41, V42 |
| **"Whole group" invite** (from voice: "Say: whole group") | Becomes a "Select my whole walking group" checkbox at the top of the invite list. | V44 |

### 2.3 Voice features removed

| Voice feature (in P1 and P2) | Change in the hi-fi prototype |
|------------------------------|-------------------------------|
| "Ask: Is there a walk coming soon?" button, mic tab in the bottom bar | Removed. The "Starting soon near you" card answers this question, and the bottom bar gets labelled tabs instead. |
| Voice search for day trips | Replaced by a search field with suggestions and "Popular with neighbours" places to tap. |
| "Read it to me" / "Hold phone to your ear" | Removed. Readability is handled with large text and high contrast. |
| Voice assistant "Step", live captions, "Say:" prompts, "Switch to voice" (P2) | Removed. |
| Shake-phone shortcut | Removed (V38). |

---

## 3. Interactive Prototype (Figma)

The two screens come from the selected Prototype 1 (classic app), redesigned with the evaluation fixes applied.

**Public link:** [Step-by-Step – Figma prototype](https://www.figma.com/proto/XXXXXXXX)

> ⚠️ Before handing in, open the link in a private window to check that it works without logging in (Share → "Anyone with the link can view").

| # | Screen | What it shows / which violations it addresses |
|---|--------|-----------------------------------------------|
| 1 | **Home** | One main "Starting soon near you" walk card, two cards for Skill exchange and Day trips, and a labelled bottom bar **Home · My plans · Safety · Profile**. No voice button, no shake shortcut. (V13, V38, V41, V42, V45) |
| 2 | **Walk Details** | The same labels as Home ("Starts / Distance / Pace"), one large "Join this walk" button, an organiser row with a phone icon, and the bottom bar and Back button still visible. (V06, V13, V20, V22) |

<!-- ![Home](img/home.png) ![Walk details](img/walk-details.png) -->

---

## 4. Plan for the Hi-Fi Prototype

The hi-fi prototype will be a touch-only smartphone app covering T1–T3, including the features moved from P2 (Section 2.2). The fixes are listed below, highest severity first, with IDs referring to Section 1.1.

### 4.1 Planned fixes

| Priority | Violations | Planned fix |
|:--------:|------------|-------------|
| **High** | V13 Navigation disappears | A Back button and the labelled bottom bar (**Home · My plans · Safety · Profile**) appear on every screen of every flow, with the same bar for retirees and students. |
| High | V34 Time format | Use the 24-hour clock everywhere, and show dates with the day name ("Tue 2 Dec, 10:00"). |
| High | V50 No onboarding | Add a 3-screen first-use introduction (walks, skill exchange, day trips) and an ⓘ next to new concepts (pace, steps, badges). |
| High | V53 Address exposed | Offer details show only the neighbourhood. The exact address is shared with both sides only after the exchange is accepted. |
| High | V49 Skill-exchange safety | Add a "How an exchange works" card, safety tips (meet in a public place first, tell someone), "Share this meeting with my trusted contact", and report/block. |
| High | V36, V37, V39, V40 Unconfirmed actions | Add one standard confirmation dialog to End walk, Cancel trip, Withdraw request and Cancel exchange. Emergency calls get a 3-second countdown with "Cancel", so they stay fast but can be stopped. |
| High | V10 "We've met – confirm" | Rename it "Mark meeting as done". It becomes active only after the meeting time. |
| High | V14, V15 No cancel / change | Add "Change or cancel" to accepted exchanges and confirmed trips. The other people are notified automatically. |
| High | V22, V18 No contact during walks | Add the organiser row (moved from P2) with a phone icon, quick messages and "Write your own". |
| High | V32 "I need help" ambiguity | "Safety" is used only for emergencies, always red and always in the same place. The skill exchange toggle becomes "I can teach / I want to learn". |
| High | V41, V42 Recognition | Every bottom-bar icon gets a text label, and "My plans" becomes a fixed tab. |
| High | V45 Crowded Home | Home keeps one primary card plus two secondary cards, with fewer tap targets (at least 48 dp) and more spacing. |
| Medium | V01 Selected state | The active toggle half or filter chip gets a filled colour and a ✓. |
| Medium | V02, V04 Request status | "See reply" appears only after the other person answers. The Request sent screen says "You'll get a notification when Taha answers". |
| Medium | V03 Trip status | The trip screen shows who has accepted / is still waiting and a reply deadline ("Answer by Thu 18:00"). |
| Medium | V07, V35 Rating | Ask a clear question with labelled options: "How was the pace?" → Too slow / Just right / Too fast, and "How was the walk?" → a 5-point scale with word labels instead of faces. |
| Medium | V08, V47 "You're in" screen | One primary button, "Show me the way to the meeting point". "Cancel my spot" becomes a secondary button away from it. |
| Medium | V12, V21 Check-in | One method only: a big "I'm here – check in" button, which notifies the organiser, followed by a clear "Checked in ✓" state. |
| Medium | V23, V33 Naming | One vocabulary across roles and screens: Walks, Skill exchange, Day trips, My plans. Both roles share the same skill categories (Cooking, Crafts & knitting, Tech help, Stories & company, Other). |
| Medium | V43, V27 Choosing a place | Offer tappable suggestions ("At my home", "Nearby café", "Library") with a small map preview, plus an optional text field. |
| Medium | V24, V26 Lists vs buttons | Keep popular places as large tappable cards, which are easier than a dropdown for older users, but make them look clearly selectable. Transport ("Minibus from Porta Nuova") is shown as plain info with an icon, not a button. |
| Medium | V44 Invite friends | Add "Select my whole walking group" (moved from P2). |
| Medium | V48 Error states | Design the empty and error states: no walks nearby, no trips found (with suggestions), request declined ("Find another student"). |
| Medium | V29 Call buttons | Use a phone icon plus a label ("📞 Call Taha"), since an icon alone isn't enough for our users. |
| Low | V20 Different labels | Use "Starts / Distance / Pace" everywhere. |
| Low | V52 Inconsistent data | Use one consistent set of personas (names, ages, dates) on every screen. |

### 4.2 Resolved by removing the voice modality

| Violations | Why they no longer apply |
|------------|--------------------------|
| V05, V16, V30, V31, V46, V51 | The voice assistant, microphone, "Say:" prompts and modality switch are removed. Search becomes an editable text field with suggestions. |
| V06 | Both audio options are removed. |
| V38 | The shake shortcut is removed. |

### 4.3 Not applicable – P2 features not carried over

| Violations | Feature | Note |
|------------|---------|------|
| V09 | "Next – Swap a skill" after a walk | Not carried over. The walk ends with "Back to home". |
| V11 | Student "Send yes to Maria" flow | P1's request flow is kept. Buttons will use natural wording ("Accept", "Suggest another time"). |
| V17 | Profile-wide personal pace | Not carried over. The pace is shown per walk. |
| V19 | Live location sharing on trips | Not carried over. If added later, it will require explicit consent and a "Pause sharing" button. |
| V28 | "Suggest a new place" | Not carried over. |

### 4.4 Other decisions for the hi-fi prototype

- **Tool:** Figma (interactive prototype), _or React / Flutter, etc._
- **Accessibility for older users:** body text ≥ 16 pt, high contrast, labels always next to icons, tap targets ≥ 48 dp, no gesture as the only way to do something
- **Flows to implement:** T1 (join a walk, check in, finish), T2 (both roles of a skill exchange), T3 (plan a trip, invite friends), plus Home, My plans and Safety
- **Division of work:** _T1 – …, T2 – …, T3 – …, Home & navigation – …_
- **Next step:** user test with real pensioners, including people with low vision or hand tremors

---

## 5. Additional Material

- **Paper prototypes:** `prototype_1_team_stars_with_both_modalities.pdf` (P1), `prototype_2_merged.pdf` (P2)
- **Individual heuristic evaluation reports:** E1 – Ali Manavi (`359254-Ali-Manavi_1.pdf`), E2 – Marco Oliviero (`s361264-Marco-Oliviero.md`), E3 – _…_ (`team_Star_violations.pdf`)
- **Evaluation sessions:**
  - P1: 20 November 2026, PoliTo campus. Facilitator Taha Shahid, computer Tommaso Mancuso.
  - P2: lab session in room R1b. _Add the date and roles._
- **What the evaluators liked:**
  - E1: the friendly, no-pressure tone ("No goals, just your trail"), concrete real-world cues ("Look for the red Step-by-Step sign next to the fountain"), short messages + a call button instead of free chat, and the two-way exchange
  - E2: a solid concept, and an intergenerational exchange that helps old skills survive and lets older people keep learning
- **Contrasting feedback to keep in mind:** E1 praised the predefined short messages, while E2 asked for free text (V18). The hi-fi prototype keeps the quick messages and adds "Write your own".
- **Previous assignments:** A1 Needfinding, A2 Storyboard & Paper Prototypes