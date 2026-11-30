# 01WMR – HCI Fundamentals (2026/2027)
 
## Step-by-Step
 
**Group "Stars":** Zarina Saden (s357940), Taha Shahid (sXXXXXX), Tommaso Mancuso (sXXXXXX), Melissa Massarenti (sXXXXXX)
 
## 1. Heuristic Evaluation – Violations
 
We built two paper prototypes for the same three tasks:
 
- **Prototype 1 (P1) – Classic smartphone app (touch)**
- **Prototype 2 (P2) – Smartphone app + voice:** the same app, usable both by touch and through a voice assistant ("Step")
**Tasks:**
 
- **Task 1 (T1): The Simple Task.** Goal: Join a spontaneous, low commitment neighborhood micro-walk to get some gentle exercise and fresh air.
- **Task 2 (T2): The Moderate Task.** Goal: Participate in an intergenerational skill exchange (teaching a craft/cooking in exchange for a small errand or tech help).
- **Task 3 (T3): The Complex Task.** Goal: Organize and participate in a single-day group outing to a location that is hard to reach by public transport (e.g., Sagra di San Michele), using voice for searching to make it simple and easier.
**Evaluators:**
 
|  | Evaluator | Prototype | Violations reported |
| --- | --- | --- | --- |
| E1 | Ali Manavi (s359254, group "Happy Path") | P1 | 23 |
| E2 | Marco Oliviero (s361264) | P2 | 23 |
| E3 | Name Surname (sXXXXXX) | P2 | 16 |
 
Duplicates are merged only within the same prototype. When two evaluators of P2 reported the same problem, it appears once, and Reported by lists both. Both evaluators gave the same severity to each merged violation. A violation linked to two heuristics is listed under the first one.
 
**Severity (Nielsen):** 0 = not a problem · 1 = cosmetic · 2 = minor · 3 = major · 4 = catastrophe
 
### 1.1 Prototype 1 – Classic smartphone app (touch)
 
P1 was evaluated by one evaluator (E1), so there are no duplicates to merge: 23 violations.
 
| ID | Heuristic | Where | Violation | Sev. | Reported by |
| --- | --- | --- | --- | --- | --- |
| P1-01 | H1 Visibility of system status | T2 – "I can teach / I need help" toggle, student filter chips | Nothing shows which toggle half or which filter chip is selected. | 2 | E1 |
| P1-02 | H1 | T2 – Waiting for reply (student) | The screen shows "Waiting for Anna" and "See Anna's reply" together, so the status contradicts itself. | 2 | E1 |
| P1-03 | H2 Match with the real world | T1 – Walk Details | "Read it to me" and "Hold phone to your ear to hear" are two audio options, and nothing explains how they differ. | 1 | E1 |
| P1-04 | H2 | T1 – Finished, "Your experience" | Five small, similar faces with no labels and no question, so the user can't tell what is being rated. | 2 | E1 |
| P1-05 | H3 User control and freedom | T1 – Walk Details to Finished | The bottom bar from Home disappears during the walk flow. The only ways out are "<" and the system Back button. | 2 | E1 |
| P1-06 | H3 | T2 – Request accepted (pensioner) | An accepted exchange can't be cancelled or moved. | 2 | E1 |
| P1-07 | H3 | T3 – Voice search listening | A misheard query can't be retried or edited. "Show results" is the only button. | 2 | E1 |
| P1-08 | H3 | T3 – Trip confirmed | A confirmed trip can't be edited or cancelled. | 2 | E1 |
| P1-09 | H4 Consistency and standards | T1 – Home card vs Walk Details | The same data has different labels: "Start / Distance" vs "Starts / Length". | 1 | E1 |
| P1-10 | H4 | T1 – Getting there | Three check-in methods appear on one screen (button, phone buzz, tap phone with organiser). | 2 | E1 |
| P1-11 | H4 | T1 – Joined to Checked in | There's no way to contact the organiser or the group, while the skill exchange flow has message and call buttons. | 2 | E1 |
| P1-12 | H4 | T2 – Retiree skills vs student filters | Retirees and students use different skill categories (Knitting vs Stories), so some offers never match. | 2 | E1 |
| P1-13 | H5 Error prevention | Home – "Shake phone to find a walk" | The shake shortcut is easy to trigger by accident, has no confirmation and can't be turned off. | 2 | E1 |
| P1-14 | H5 | T1 – Checked in | "End my walk" acts on a single tap with no confirmation. | 2 | E1 |
| P1-15 | H5 | T2 – Request accepted (both roles) | "We've met – confirm" is active before the meeting has happened. | 2 | E1 |
| P1-16 | H5 | T2 – Request sent (student) | "Withdraw request" is small plain text with no confirmation. | 1 | E1 |
| P1-17 | H6 Recognition rather than recall | Home – bottom bar | The icons (home, calendar, mic) have no labels. | 2 | E1 |
| P1-18 | H7 Flexibility and efficiency, H4 | T2 – Send a request, "Where? Type it in" | The meeting place must be typed, while every other choice is a tap. | 2 | E1 |
| P1-19 | H8 Aesthetic and minimalist design | Home | The screen is crowded with many tap areas close together, so the main action gets lost. | 2 | E1 |
| P1-20 | H9 Error recovery | T2, T3 | No error states: voice not understood, no trip found, request declined. | 2 | E1 |
| P1-21 | H10 Help and documentation | T2 – Request accepted (student), "Disclaimer" | There's no explanation of how an exchange works and no safety advice for meeting a stranger. | 2 | E1 |
| P1-22 | Non-heuristic | T2 – pensioner vs student screens | Names and dates don't match between screens (Taha vs "Call Luca", 11 Nov vs Thu 12). | 1 | E1 |
| P1-23 | Non-heuristic (privacy/safety) | T2 – Offer details (student) | The retiree's home address is visible to every student before she accepts any request. | 3 | E1 |
 
### 1.2 Prototype 2 – Smartphone app + voice
 
P2 was evaluated by two evaluators (E2: 23 violations, E3: 16). Three violations were reported by both evaluators and are merged (P2-27, P2-28, P2-31), giving 36 violations.
 
**Merged violations (P2):**
 
| Merged ID | Violation | E2 (Marco Oliviero) | E3 | Severity |
| --- | --- | --- | --- | --- |
| P2-27 | "Finish walk" / "End trip" end the activity with no confirmation | #15 – "End trip" (H5), sev. 3 | #9 – "Finish Walk" and "End trip" (H5), sev. 3 | 3 |
| P2-28 | "Cancel outing" has no confirmation | #14 – "Cancel outing" (H5), sev. 3 | #10 – "Cancel outing", touch and voice (H5), sev. 3 | 3 |
| P2-31 | Friends must be invited one by one, no "whole group" option | #13 – Invite friends (H7), sev. 2 | #13 – Invite friends (H7), sev. 2 | 2 |
 
| ID | Heuristic | Where | Violation | Sev. | Reported by |
| --- | --- | --- | --- | --- | --- |
| P2-01 | H1 Visibility of system status | T3 – Outing details | The outing is "confirmed when 5 join", but there is no deadline and nothing says what happens if not enough people join. | 3 | E3 |
| P2-02 | H1 | T2 – Request sent | It's unclear how and when the user will be told about the reply ("Email or SMS" and "In-app notification" look like choices). | 2 | E3 |
| P2-03 | H1 | Voice screens – microphone | Nothing shows whether the system is listening. | 3 | E2 |
| P2-04 | H2 Match with the real world | T1 – You're in, "Show me the way" | It's unclear whether the button shows the walk route or the way to the meeting point. | 2 | E2 |
| P2-05 | H2 | T1 – Walk completed, "Next – Swap a skill" | The button has two meanings, and it's unclear why skill swapping appears after a walk. | 2 | E2 |
| P2-06 | H2 | T2 – Request confirmed / accepted, "We've met – confirm" | The label doesn't make clear what the button does. | 3 | E2 |
| P2-07 | H2 | T2 – Request detail, "Send yes to Maria" | The label is mechanical and unnatural. | 2 | E2 |
| P2-08 | H2 | T1 – Check in, "Check in – Say hello to the organizer" | The label mixes a system action with a social action. Does tapping notify the organiser? | 2 | E3 |
| P2-09 | H3 User control and freedom | Many touch and voice screens (Request sent, Request accepted, On the trip, Walk booked, Checked in, …) | The Back button and the menu are missing from the header. | 4 | E2 |
| P2-10 | H3 | Voice screens (T1–T3) | A misunderstood command can't be undone or corrected, and there's no consistent way back ("Say: Back to start" appears only once). | 3 | E3 |
| P2-11 | H3 | Global – personal pace | The pace is filled in automatically from the profile and can't be changed for a single walk. | 2 | E2 |
| P2-12 | H3 | T2 – Send message / Decline request | Only predefined messages are available, with no free text. | 2 | E2 |
| P2-13 | H3 | T3 – On the trip | Location sharing starts without consent and can't be paused without ending the trip. | 3 | E3 |
| P2-14 | H4 Consistency and standards | Most screens | The bottom navigation bar appears on the first screens and then disappears. | 3 | E2 |
| P2-15 | H4 | T1 – Propose a walk, "Popular places" | The popular places look like a list of selectable items instead of a standard picker. | 2 | E2 |
| P2-16 | H4 | Help & Safety | "Emergency" and "Trusted contact" appear twice: once as unclear items, then again as buttons. | 3 | E2 |
| P2-17 | H4 | T3 – Group outings, "Minibus" | Transport information is drawn like a button. | 2 | E2 |
| P2-18 | H4 | T3 – Suggest a new place | The place is a free text box instead of a map picker. | 3 | E2 |
| P2-19 | H4 | T3 – Suggest a new place, "Send suggestion" | "Send" suggests messaging someone, but here it publishes the suggestion. | 1 | E2 |
| P2-20 | H4 | Many screens, "Call …" | Calls start from a text button instead of the usual phone icon next to the contact. | 1 | E2 |
| P2-21 | H4 | Voice screens | The microphone button is at the top instead of the usual bottom position. | 1 | E2 |
| P2-22 | H4 | Menu, "Switch to voice" | Switching modality is a menu item that navigates away instead of a toggle. | 3 | E2 |
| P2-23 | H4 | T1 / T3 safety button vs T2 skill exchange | "I need help" means "emergency" in walks but "I want to learn" in skill exchange. There are also several variants (Help, I'm lost – help, Emergency help). | 3 | E3 |
| P2-24 | H4 | Bottom bar and screen titles | The same features have different names (TRIPS / Group outings / Outing, SKILLS / Learn / Meetings), and the bottom bar changes with the role. | 2 | E3 |
| P2-25 | H4 | T1 – Propose a walk / Walk published | The time picker uses AM/PM, while the rest of the app uses the 24-hour clock ("Tomorrow 10:00" is ambiguous). | 4 | E3 |
| P2-26 | H4 | Walk completed / Outing completed | Three rating options aren't enough compared with the usual rating scales. | 1 | E2 |
| P2-27 | H5 Error prevention | T1 – "Finish walk", T3 – "End trip" | One tap ends the activity, with no confirmation and right next to the help button. It's unclear what happens if the trip is ended early. | 3 | E2, E3 |
| P2-28 | H5 | T3 – Outing details (touch), "Say: Cancel outing" (voice) | Cancelling the outing for the whole group has no confirmation. | 3 | E2, E3 |
| P2-29 | H5 | Help & Safety – "Call 112", "Call my contact" | One tap starts an (emergency) call. | 2 | E3 |
| P2-30 | H6 Recognition rather than recall | Global navigation | "My plans" can only be reached from some confirmation screens. It isn't in the bottom bar. | 3 | E3 |
| P2-31 | H7 Flexibility and efficiency | T3 – Invite friends (touch) | Friends must be selected one by one, with no "select all" / "whole group" (which the voice modality has). | 2 | E2, E3 |
| P2-32 | H8 Aesthetic and minimalist design | Voice screens | The transcript, live captions, several "Say:" prompts and the map/cards all appear at once: too much text. | 2 | E2 |
| P2-33 | H8 | T1 – You're in | "Show me the way", "Cancel my spot" and "Home" have the same weight, and the destructive one is in the middle. | 2 | E3 |
| P2-34 | H10 Help and documentation | Whole app | No onboarding. Pace levels, badges, phone bumping and disclaimers are never explained. | 4 | E3 |
| P2-35 | H10 | Voice screens, "Say: …" suggestions | Nothing says that the "Say:" suggestions can also be tapped. | 1 | E2 |
| P2-36 | Non-heuristic (safety) | T2 – whole skill exchange flow | Strangers meet in person, but there are no safety features (report/block, sharing the meeting with a trusted contact, a Help & Safety route). | 3 | E3 |
 
### 1.3 Summary
 
| Heuristic | P1 | P2 |
| --- | --- | --- |
| H1 Visibility of system status | 2 | 3 |
| H2 Match with the real world | 2 | 5 |
| H3 User control and freedom | 4 | 5 |
| H4 Consistency and standards | 4 | 13 |
| H5 Error prevention | 4 | 3 |
| H6 Recognition rather than recall | 1 | 1 |
| H7 Flexibility and efficiency of use | 1 | 1 |
| H8 Aesthetic and minimalist design | 1 | 2 |
| H9 Error recognition and recovery | 1 | 0 |
| H10 Help and documentation | 1 | 2 |
| Non-heuristic | 2 | 1 |
| **Total** | **23** | **36** |
 
| Severity | P1 | P2 |
| --- | --- | --- |
| 4 – Catastrophe | 0 | 3 |
| 3 – Major | 1 | 14 |
| 2 – Minor | 18 | 14 |
| 1 – Cosmetic | 4 | 5 |
 
**P1** has mostly minor problems: missing controls after a decision (P1-05 to P1-08, P1-11), labels and categories that change between screens (P1-09 to P1-12), and actions that are easy to trigger by mistake (P1-13 to P1-16, P1-19). The one major issue is privacy: the home address is visible before acceptance (P1-23).
 
**P2** has many more major problems. Navigation disappears (P2-09, P2-14), names, time formats and the meaning of "I need help" are inconsistent (P2-23 to P2-25), and destructive actions have no confirmation (P2-27, P2-28). On top of that, the voice modality brings its own problems (P2-03, P2-10, P2-21, P2-22, P2-32, P2-35).
 
## 2. Selected Paper Prototype
 
**Selected: Prototype 1 – Classic smartphone app (touch).** Prototype 2 is dropped, including its voice-assistant mode. Voice stays only as an input option, like in messaging apps: wherever the user searches or writes a message, they can type or tap the mic to speak or record a voice message. Some of P2's touch features are moved into P1 (see 2.2).
 
### 2.1 Why we chose it
 
- **Fewer serious problems.** P1 has 1 major violation out of 23 and none catastrophic. P2 has 17 major or catastrophic violations out of 36.
- **The voice assistant added problems instead of solving them.** Six P2 violations come from controlling the whole app by voice (P2-03, P2-10, P2-21, P2-22, P2-32, P2-35): no listening indicator, no way to correct a misheard command, cluttered screens and a confusing modality switch. Voice control is also awkward outdoors and in public places, which is exactly where walks and trips happen.
- **Voice is still useful for input.** Typing is the hardest input for many older users (P1-18). So we keep voice only where it replaces typing, in search and in messages, the way messaging apps let you type or record a voice message. The user can always see and edit what was understood.
- **Two modalities doubled the consistency problems.** Keeping touch and voice aligned (same shortcuts, same names, same navigation) caused several of P2's H4 and H7 violations (P2-22, P2-24, P2-31). H4 alone has 13 violations in P2 against 4 in P1.
- **P1's problems are easy to fix.** Most are minor (severity 2) and come down to missing buttons, labels or confirmations. Fixing them doesn't change the structure of the app.
- **Familiar patterns.** A touch app with a mic button next to text fields works like the messaging apps that most smartphone users already know.
### 2.2 Features moved from Prototype 2
 
P2's touch screens already contained solutions to several of P1's violations. We move these features into the hi-fi prototype, and we fix the violations that the evaluators found in them:
 
| Feature from P2 (touch) | How we integrate it into P1 | P1 violations it solves | P2 violations we avoid while moving it |
| --- | --- | --- | --- |
| "Who's coming" + "Call organiser" in the walk flow | Add an organiser row (phone icon) to the Joined / Getting there / Checked in screens. It also offers quick messages ("I'm running late", "I can't find the group") plus typing or recording a voice message. | P1-11 | P2-12, P2-20 |
| Cancel with "Are you sure?" ("Cancel my spot", "Cancel exchange") | Use one confirmation dialog for every destructive action. Add "Change or cancel" to accepted exchanges and confirmed trips. | P1-06, P1-08, P1-14, P1-16 | P2-27, P2-28 |
| Help & Safety page | Becomes a "Safety" tab with one emergency button, one trusted-contact button (each with a short confirmation) and safety tips for skill exchanges. | P1-21 | P2-16, P2-29, P2-36 |
| My plans (all walks, meetings and outings) | Becomes a tab in the bottom bar. | P1-17 | P2-30 |
| "Whole group" invite (from voice: "Say: whole group") | Becomes a "Select my whole walking group" checkbox at the top of the invite list. | – (speeds up T3) | P2-31 |
 
### 2.3 Voice: what we keep and what we remove
 
| Voice feature | In the hi-fi prototype |
| --- | --- |
| Voice search in Day trips (P1) | **Kept.** A mic button inside the search field lets the user type or speak. While listening, the button pulses and says "Listening…". The recognised words appear in the field so they can be edited, and "Try again" is always there. (P1-07, P2-03, P2-10) |
| Messages to the organiser or the student | **Added.** Every message field offers quick replies, typing, or holding the mic to record a voice message, like in messaging apps. The same mic can be used to say the meeting place. (P1-11, P1-18, P2-12) |
| "Ask: Is there a walk coming soon?" button, mic tab in the bottom bar | **Removed.** The "Starting soon near you" card answers this question, and the bottom bar gets labelled tabs instead. |
| "Read it to me" / "Hold phone to your ear" | **Removed** (P1-03). Readability is handled with large text and high contrast. |
| P2 voice assistant "Step", live captions, "Say:" prompts, "Switch to voice" | **Removed** (P2-22, P2-32, P2-35). |
| Shake-phone shortcut | **Removed** (P1-13). |
 
## 3. Interactive Prototype (Figma)
 
The two screens come from the selected Prototype 1 (classic app), redesigned with the evaluation fixes applied.
 
**Public link:** [Step-by-Step – Figma prototype](https://www.figma.com/proto/XXXXXXXX)
 
Before handing in, open the link in a private window to check that it works without logging in (Share → "Anyone with the link can view").
 
| # | Screen | What it shows / which violations it addresses |
| --- | --- | --- |
| 1 | Home | One main "Starting soon near you" walk card, two cards for Skill exchange and Day trips, and a labelled bottom bar Home · My plans · Safety · Profile. No voice button, no shake shortcut. (P1-05, P1-13, P1-17, P1-19) |
| 2 | Walk Details | The same labels as Home ("Starts / Distance / Pace"), one large "Join this walk" button, an organiser row with a phone icon, and the bottom bar and Back button still visible. (P1-03, P1-05, P1-09, P1-11) |
 
## 4. Plan for the Hi-Fi Prototype
 
The hi-fi prototype will be a touch app covering T1–T3, with voice as an input option for search and messages, and the features moved from P2 (Section 2.2). The fixes are listed below, highest severity first, with IDs referring to Sections 1.1 (P1) and 1.2 (P2). Every P1 violation is fixed or removed. P2 violations are listed where they concern a feature we keep or move, or a lesson that also applies to P1.
 
### 4.1 Planned fixes
 
| Priority | Violations | Planned fix |
| --- | --- | --- |
| High | P1-05 (also P2-09, P2-14) Navigation disappears | A Back button and the labelled bottom bar (Home · My plans · Safety · Profile) appear on every screen of every flow, with the same bar for retirees and students. |
| High | P1-23 Address exposed | Offer details show only the neighbourhood. The exact address is shared with both sides only after the exchange is accepted. |
| High | P1-21 (also P2-36) Skill-exchange guidance and safety | Add a "How an exchange works" card, safety tips (meet in a public place first, tell someone), "Share this meeting with my trusted contact", and report/block. |
| High | P1-07 (also P2-03, P2-10, P2-21) Voice search | Mic button inside the search field, at the same place as in messaging apps. While listening it pulses and says "Listening…". The recognised words appear in the field, where they can be edited, with "Try again" and the keyboard always available. |
| High | P1-14, P1-16 (also P2-27, P2-28, P2-29) Unconfirmed actions | Add one standard confirmation dialog to End walk, Cancel trip, Withdraw request and Cancel exchange. Emergency calls get a 3-second countdown with "Cancel", so they stay fast but can be stopped. |
| High | P1-15 (also P2-06) "We've met – confirm" | Rename it "Mark meeting as done". It becomes active only after the meeting time. |
| High | P1-06, P1-08 No cancel / change | Add "Change or cancel" to accepted exchanges and confirmed trips. The other people are notified automatically. |
| High | P1-11 (also P2-12, P2-20) No contact during walks | Add the organiser row (moved from P2) with a phone icon. Messages can be a quick reply, typed text or a recorded voice message. |
| High | P1-17 (also P2-30) Unlabelled icons | Every bottom-bar icon gets a text label, and "My plans" becomes a fixed tab. |
| High | P1-19 Crowded Home | Home keeps one primary card plus two secondary cards, with fewer tap targets (at least 48 dp) and more spacing. |
| High | P2-34 No onboarding (P1 has none either) | Add a 3-screen first-use introduction (walks, skill exchange, day trips) and an info icon next to new concepts (pace, steps, badges, the mic button). |
| High | P2-23 "I need help" ambiguity (P1 uses "I need help" in the skill exchange) | "Safety" is used only for emergencies, always red and always in the same place. The skill exchange toggle becomes "I can teach / I want to learn". |
| Medium | P1-01 Selected state | The active toggle half or filter chip gets a filled colour and a check mark. |
| Medium | P1-02 (also P2-02) Request status | "See reply" appears only after the other person answers. The Request sent screen says "You'll get a notification when Taha answers". |
| Medium | P1-04 (also P2-26) Rating | Ask a clear question with labelled options: "How was the pace?" → Too slow / Just right / Too fast, and "How was the walk?" → a 5-point scale with word labels instead of faces. |
| Medium | P1-10 (also P2-08) Check-in | One method only: a big "I'm here – check in" button, which notifies the organiser, followed by a clear "Checked in" state. |
| Medium | P1-12 (also P2-24) Naming | One vocabulary across roles and screens: Walks, Skill exchange, Day trips, My plans. Both roles share the same skill categories (Cooking, Crafts & knitting, Tech help, Stories & company, Other). |
| Medium | P1-18 (also P2-18) Choosing a place | Offer tappable suggestions ("At my home", "Nearby café", "Library") with a small map preview, plus a text field where the user can type or use the mic. |
| Medium | P1-20 Error states | Design the empty and error states: voice not understood ("Sorry, I didn't catch that – try again or type"), no walks nearby, no trips found (with suggestions), request declined ("Find another student"). |
| Medium | P2-04, P2-33 "You're in" screen (P1's Joined screen has the same buttons) | One primary button, "Show me the way to the meeting point". "Cancel my place" becomes a secondary button away from it. |
| Medium | P2-01 Trip status | The trip screen shows who has accepted / is still waiting and a reply deadline ("Answer by Thu 18:00"). |
| Medium | P2-31 Invite friends | Add "Select my whole walking group" (moved from P2). |
| Medium | P2-15, P2-17 Lists vs buttons | Keep popular places as large tappable cards, which are easier than a dropdown for older users, but make them look clearly selectable. Transport ("Minibus from Porta Nuova") is shown as plain info with an icon, not a button. |
| Medium | P2-25 Time format | Keep the 24-hour clock everywhere (P1 already uses it), and show dates with the day name ("Tue 2 Dec, 10:00"). |
| Low | P1-09 Different labels | Use "Starts / Distance / Pace" everywhere. |
| Low | P1-22 Inconsistent data | Use one consistent set of personas (names, ages, dates) on every screen. |
 
### 4.2 Resolved by removing features
 
| Violations | Why they no longer apply |
| --- | --- |
| P1-03 | Both audio options ("Read it to me", "Hold phone to your ear") are removed. |
| P1-13 | The shake shortcut is removed. |
| P2-22, P2-32, P2-35 | These come from P2's voice-assistant mode. The assistant, the "Say:" prompts, the live captions and the modality switch are not carried over. Voice stays only as an input option. |
 
### 4.3 Not applicable – P2 features not carried over
 
| Violations | Feature | Note |
| --- | --- | --- |
| P2-05 | "Next – Swap a skill" after a walk | Not carried over. The walk ends with "Back to home". |
| P2-07 | Student "Send yes to Maria" flow | P1's request flow is kept. Buttons will use natural wording ("Accept", "Suggest another time"). |
| P2-11 | Profile-wide personal pace | Not carried over. The pace is shown per walk. |
| P2-13 | Live location sharing on trips | Not carried over. If added later, it will require explicit consent and a "Pause sharing" button. |
| P2-19 | "Suggest a new place" | Not carried over. |
 
### 4.4 Other decisions for the hi-fi prototype
 
- **Tool:** Figma (interactive prototype), or React / Flutter, etc.
- **Accessibility for older users:** body text at least 16 pt, high contrast, labels always next to icons, tap targets at least 48 dp, no gesture as the only way to do something
- **Flows to implement:** T1 (join a walk, check in, finish), T2 (both roles of a skill exchange), T3 (plan a trip, invite friends), plus Home, My plans and Safety
- **Division of work:** T1 – …, T2 – …, T3 – …, Home & navigation – …
- **Next step:** user test with real pensioners, including people with low vision or hand tremors
## 5. Additional Material
 
- **Paper prototypes:** prototype_1_team_stars_with_both_modalities.pdf (P1), prototype_2_merged.pdf (P2)
- **Individual heuristic evaluation reports:** E1 – Ali Manavi (359254-Ali-Manavi_1.pdf), E2 – Marco Oliviero (s361264-Marco-Oliviero.md), E3 – … (team_Star_violations.pdf)
- **Evaluation sessions:**
  - P1: 20 November 2026, PoliTo campus. Facilitator Taha Shahid, computer Tommaso Mancuso.
  - P2: lab session in room R1b. Add the date and roles.
- **What the evaluators liked:**
  - E1: the friendly, no-pressure tone ("No goals, just your trail"), concrete real-world cues ("Look for the red Step-by-Step sign next to the fountain"), short messages + a call button instead of free chat, and the two-way exchange
  - E2: a solid concept, and an intergenerational exchange that helps old skills survive and lets older people keep learning
- **Contrasting feedback to keep in mind:** E1 praised the predefined short messages, while E2 asked for free text (P2-12). The hi-fi prototype keeps the quick messages and adds typing or a recorded voice message.
- **Previous assignments:** A1 Needfinding, A2 Storyboard & Paper Prototypes
 