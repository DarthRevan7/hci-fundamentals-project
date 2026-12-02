# 01WMR – HCI Fundamentals (2026/2027)

## Step-by-Step

**Group "Stars":**

| **Name** | **Student Number** |
| --- | --- |
| Zarina Saden | s357940 |
| Taha Shahid | s375046 |
| Tommaso Mancuso | s342958 |
| Melissa Massarenti | s351695 |

## 1. Heuristic Evaluation – Violations

We built two paper prototypes for the same three tasks:

- **Prototype 1 (P1) – Classic smartphone app (touch)**
- **Prototype 2 (P2) – Smartphone app + voice:** the same app, usable both by touch and through a voice assistant ("Step")

**Tasks:**

- **Task 1 (T1): The Simple Task:** Join a spontaneous, low commitment neighborhood micro-walk to get some gentle exercise and fresh air.
- **Task 2 (T2): The Moderate Task:** Participate in an intergenerational skill exchange (teaching a craft/cooking in exchange for a small errand or tech help).
- **Task 3 (T3): The Complex Task**: Organize and participate in a single-day group outing to a location that is hard to reach by public transport (e.g., Sagra di San Michele), using voice for searching to make it simple and easier.

**Evaluators:**

|  | Evaluator | Prototype | Violations reported |
| --- | --- | --- | --- |
| E1 | Ali Manavi (s359254, group "Happy Path") | P1 | 23 |
| E2 | Marco Oliviero (s361264) | P2 | 23 |
| E3 | Marco Rubino | P2 | 16 |

Duplicates are merged only within the same prototype. Some problems in P2 were found by both evaluators.

### 1.1 Prototype 1 – Classic smartphone app (touch)

P1 was evaluated by one evaluator (E1), hence there are no duplicates to merge. In total, there are 23 violations.

| ID | Heuristic | Where | Violation | Why | Sev. | Reported by |
| --- | --- | --- | --- | --- | --- | --- |
| P1-01 | H1 | T2, Skill exchange screen (“I can teach \| I need help” toggle) and Browse offers (filter chips). | The two options are drawn as two halves of one box, and nothing shows which one is selected. The same happens with the student’s filter chips (All, Cooking, Craft, Stories): no chip is marked as active. | Users need to see at a glance which mode they are in. The user cannot tell whether the list below (Cooking, Craft, Tech help, Knitting) is for teaching or for getting help. | 2 (at every exchange; can send the user down the wrong flow). | E1 |
| P1-02 | H1 | T2, Waiting for reply (student). | The screen shows an hourglass and “Waiting for Anna”, but also a “See Anna’s reply” button, although Anna has not answered yet. | What a screen says about a request must match what has actually happened. The waiting message and the reply button contradict each other, so the student cannot tell whether Anna has answered. | 2 (every request; confusing status at a key moment). | E1 |
| P1-03 | H2 | T1, Walk Details. | The screen offers “Read it to me” and, below “Join this walk”, “hold phone to your ear to hear”. These are two audio options, and nothing explains how they differ. | Labels and functions should be self-explanatory for the people using the app. The user must guess whether these are the same function and what holding the phone to the ear will do. | 1 (optional feature; low impact). | E1 |
| P1-04 | H2 | T1, Finished screen (“Lovely walk”), “Your experience”. | The walk is rated with five small faces and no text. The three middle faces look very similar, and nothing says what is being rated: the walk, the pace or the group. | A feedback question should be asked in a form this audience already knows. Many older users do not use emojis, and small faces with subtle differences are hard to tell apart, especially with weaker eyesight. The user must guess both the question and the meaning of each face, so the feedback collected may be wrong. | 2 (after every walk; the main feedback of the task becomes unreliable). | E1 |
| P1-05 | H3 | T1, all screens from Walk Details to Finished. | The app’s bottom bar shown on Home (home, calendar, mic) is not shown on any walk screen. The only ways out are the ”<” in the header or the phone’s system Back. Only the last screen offers “Back to home”. | People need a visible way to leave a flow at any point. During a walk, the user cannot jump to Home, the calendar or voice help without stepping back through every screen. The bar also appears on Home and then disappears (H4). | 2 (on every walk; slows navigation and can make the user feel trapped in the flow). | E1 |
| P1-06 | H3 | T2, Request Accepted (pensioner). | After Taha accepts, the screen offers only “Call Luca” and “We’ve met – confirm”. There is no option to cancel or move the exchange, unlike a walk, which offers “Cancel my place”. | Plans change, and the app should let users react to that. If Anna cannot come, she must phone or simply not show up. | 2 (likely in many exchanges; affects another person). | E1 |
| P1-07 | H3 | T3, Voice Search Listening. | The recognised sentence is shown (“trip to parco dora next Saturday”), but the only button is “Show results”. There is no “try again” and no way to edit the text. | A misheard sentence needs a quick way to be corrected. If the speech is misheard, the user must go back and start the search again. | 2 (voice recognition errors are frequent; moderate impact). | E1 |
| P1-08 | H3 | T3, Trip confirmed (“Your outing”). | The screen shows the trip, the people coming, the date and the address, but the only action is “Back to home”. There is no way to edit the trip or cancel it. | A decision taken in the app should stay reversible. Once the trip is set, the organiser cannot react to a change of plan. | 2 (every outing; affects several people). | E1 |
| P1-09 | H4 | T1, Home walk card and Walk Details. | The same data is labelled “Start / Distance / Pace” on Home and “Starts / Length / Pace” on Walk Details. | One piece of information deserves one name throughout the app. Different words make the user wonder whether the values are the same. | 1 (cosmetic; low impact). | E1 |
| P1-10 | H4 | T1, Getting there. | Three different check-in methods appear on one screen: the “Check in” button, “phone buzz upon reaching place” and “tap phone with organizer”. | A single action works best with a single, obvious method. The user does not know which method is required or whether the check-in already happened. | 2 (on every walk; the user may not be checked in). | E1 |
| P1-11 | H4 | T1, Joined, Getting there and Checked in. | “Walking with you” lists Person A, B and C, but the names cannot be tapped, and no screen offers a way to contact the organiser or the group. The Skill exchange flow, by contrast, offers a message and a call button. | When two flows face the same need, they should solve it in the same way. If the user is late, cannot find the meeting point or must leave early, she can only cancel or arrive unannounced (H3). | 2 (frequent in real walks; the group may wait for her or leave without her). | E1 |
| P1-12 | H4 | T2, Skill exchange (pensioner) and Browse offers (student). | Retirees choose their skill from Cooking, Craft, Tech help and Knitting, while students filter offers by All, Cooking, Craft and Stories. Students cannot find Knitting, and retirees cannot offer Stories. | Retirees and students should share one vocabulary of skills. Otherwise offers and searches do not meet, and some exchanges can never be matched. | 2 (every search; some skills become invisible). | E1 |
| P1-13 | H5 | Home, “Shortcut: shake phone to find a walk now”. | Shaking the phone triggers a search for a walk. Nothing shows how to turn this off, and no confirmation appears before it acts. | The design should make unwanted actions hard to trigger. Phones get shaken by accident while walking, in a bag, or with hand tremors, which are common in the target group. The app can then start an action the user never asked for. | 2 (likely during walks; confusing but recoverable). | E1 |
| P1-14 | H5 | T1, Checked in. | “End my walk” ends the walk with one tap, and no confirmation is shown. | A mis-tap in the middle of a walk ends it and may cut the step count. A short confirmation would prevent this. | 2 (on every walk; the walk record is lost). | E1 |
| P1-15 | H5 | T2, Request Accepted (pensioner and student). | “We’ve met – confirm” is active right after acceptance, before the meeting date. | An accidental tap marks the exchange as done before it happened. The button should only become active after the meeting time. | 2 (every exchange; moderate impact). | E1 |
| P1-16 | H5 | T2, Request sent (student), “withdraw req.”. | Withdrawing the request is small plain text at the bottom, with no confirmation. | An action that cancels something should ask before acting. The student can withdraw a request by accident. | 1 (rare; easy to send again). | E1 |
| P1-17 | H6 | Home, bottom bar. | The three icons (house, calendar with tick, microphone) have no labels. | Icons without words force users to memorise what each one does. Older users must try each icon to learn what it does, and the calendar icon could mean “my plans” or “book”. | 2 (frequent; matters most at first use). | E1 |
| P1-18 | H7, H4 | T2, Send a request (pensioner), “Where? Type it in”. | Every other choice on the screen is a tap (skills, day and time), but the meeting place must be typed, and there is no voice option. Voice input is offered elsewhere in the app (“Ask: Is there a walk coming soon?” on Home, “Tap and say it” in Day trips), but not here. | Frequent steps should be quick for the target user, and an input method offered in one part of the app should be available in similar steps. Typing is the hardest input for many older users; a voice option, or suggested places (e.g. “at my home”, a nearby café), would make this step easy. | 2 (every request; slows down and may stop the user). | E1 |
| P1-19 | H8 | Home (“Good morning, Anna”). | One screen holds the date, the greeting, an “Ask: Is there a walk coming soon?” voice button, the “Starting soon near you” walk card with image and three data boxes, a shake-shortcut hint, two “More to do” cards, the “3 walks this month” line and the bottom bar. Most of these are tappable and placed close together. | With so many items fighting for attention, the main action, joining a walk, gets lost. For older users, many close, similar tap areas make the screen hard to scan and easy to mis-tap (H5). | 2 (every time the app opens; matters most for new users). | E1 |
| P1-20 | H9 | T2 and T3, voice search and requests. | No screen shows what happens when things go wrong: the voice is not understood, no trip is found, or a request is declined. The prototype only shows successful results. | When something fails, users need to know what happened and what to do next; here they are left without guidance. The low fidelity of the prototype may explain part of this. | 2 (likely in real use; moderate impact). | E1 |
| P1-21 | H10 | T2, Request Accepted (student), “Disclaimer”. | The only guidance is a “Disclaimer” drawn as lines. Nothing explains how an exchange works, what is expected from both sides, or basic safety advice for meeting a stranger at home. | Guidance should be available exactly where the user needs it. A retiree and a student meeting for the first time especially need this guidance. | 2 (matters most at first use; safety-related). | E1 |
| P1-22 | Non-heuristic | T2, pensioner and student screens. | Names and dates do not match between screens. On Request Accepted the student is Taha, but the button says “Call Luca”. The pensioner sees the meeting on “Thursday 11 Nov”, the student on “Thu 12”. “Tommy” is a 39-year-old student in one list and an 80-year-old retiree in another. | Inconsistent data makes the scenario hard to follow during testing and reduces trust. | 1 (cosmetic, but confusing). | E1 |
| P1-23 | Non-heuristic (privacy/safety) | T2, Offer details (student), “Address”. | Anna’s address is shown to any student who opens her offer, before she has received or accepted any request. | The home address of an older person, often living alone, is exposed to every student who browses offers. It should be shown only after both sides accept the exchange. | 3 (every offer viewed; serious safety risk for the target group). | E1 |

### 1.2 Prototype 2 – Smartphone app + voice

P2 was evaluated by two evaluators (E2: 23 violations, E3: 16). Three violations were reported by both evaluators and are merged (P2-13, P2-14, P2-15), giving 36 violations. Both evaluators gave the same severity levels to merged violations.

**Merged violations (P2):**

| Merged ID | Violation | E2 (Marco Oliviero) | E3 | Severity |
| --- | --- | --- | --- | --- |
| P2-15 | "Finish walk" / "End trip" end the activity with no confirmation | #15 – "End trip" (H5), sev. 3 | #9 – "Finish Walk" and "End trip" (H5), sev. 3 | 3 |
| P2-14 | "Cancel outing" has no confirmation | #14 – "Cancel outing" (H5), sev. 3 | #10 – "Cancel outing", touch and voice (H5), sev. 3 | 3 |
| P2-13 | Friends must be invited one by one, no "whole group" option | #13 – Invite friends (H7), sev. 2 | #13 – Invite friends (H7), sev. 2 | 2 |

| ID | Heuristic | Where | Violation | Why | Sev. | Reported by |
| --- | --- | --- | --- | --- | --- | --- |
| P2-01 | H2 | Page "Join the walk" | Button "Show me the way" | The button is not clear on what will happen after pressing on it, if it will show the path of the walk or the way to arrive to the meeting point. | 2 | E2 |
| P2-02 | H4 | Page "Walk completed" and "Outing completed" | Options of "How was the pace" and "How was it" | Following the standards of evaluating an experience three options are not enough. | 1 | E2 |
| P2-03 | H3 | Globally in the application | Personal "Pace" definition | Before a walk, the personal pace is automatically inserted, taking the pace globally defined in the profile, but it should be a field which the user could leave pre-compiled or fill at the moment. | 2 | E2 |
| P2-04 | H4 | Page "Propose a new walking trip" | Field "Popular places" | If a list of popular places is listed, it shouldn't be in a list of selectable items, but in a dropdown menu. | 2 | E2 |
| P2-05 | H4 | Page "Help & Safety" | The page itself | There are some redundant items in the page. First there are two items "Emergency" and "Trusted Contact" which are not clear if they are a button or just a display item, but then there are again the two respective buttons. | 3 | E2 |
| P2-06 | H2 | Page "Walk completed" | Button "Next - Swap a skill" | The button is very unclear on what its action is since it has two definitions of two different possibilities, which both are not clear on what will be. What does "Next" or "Swap a skill" mean and why put these here if the walk is completed? | 2 | E2 |
| P2-07 | H2 | Pages "Request confirmed" and "Request accepted" | Button "We've met - confirm" | The action the button will do is not clear since it is written in a bad way. What does "We've met" mean in this case? | 3 | E2 |
| P2-08 | H3 | Page "Send message/contact" and "Decline Request" | The whole page | If the purpose is to contact the user by message, he should be free to type any message he wants, not be enforced on some predefined messages. | 2 | E2 |
| P2-09 | H2 | Page "Request detail page" | Button "Send yes to Maria" | The text of the button is too mechanic and unnatural. | 2 | E2 |
| P2-10 | H4 | Page "Group outings main screen" | Item "Minibus" | Under the button of see details about a group trip, the item "Minibus" feels like a button but instead is simply an information about the mean of transport. | 2 | E2 |
| P2-11 | H4 | Page "Suggest new place" | "Place" field | Since it is a field to select a place, it should be a map field, not a text box. | 3 | E2 |
| P2-12 | H4 | Page "Suggest new place" | Button "Send suggestion" | If in a button it is written "Send", it usually indicates an action to send some informations to some contacts (like in messaging applications), but here it is used to indicate the publishing of a suggestion, which is not intuitive. | 1 | E2 |
| P2-13 | H7 | **E2:** Page "Invite friend for outing" (touch modality) **E3:** Task 3 (touch), "Invite friend" screen. | **E2:** Participants selection list **E3:** Friends are chosen one by one from "Past walk participants", with no "select all" and no way to invite other people. The voice version has "Say: whole group", but touch does not. | **E2:** The user has to manually select each friend one by one (or bump phones individually) to send invitations. There is no shortcut like "Select all" or "Invite my walking group", which instead exists in the voice modality. **E3:** Frequent users are slowed down, and the two modalities do not have the same shortcuts. | **E2:** 2 **E3:** 2 | E2, E3 |
| P2-14 | H5 | **E2:** Page "Outing details" **E3:** Task 3, "Outing details" screen (touch) and "Waiting for answers" screen (voice: "Say: Cancel outing"). | **E2:** Button "Cancel outing" **E3:** "Cancel outing" cancels the trip for the whole group, but no confirmation step is shown. In voice it is a single sentence. | **E2:** There is no confirmation button for the cancellation, so if an user presses on it by mistake, he cannot recover from the error. **E3:** It is a destructive action that affects other people. A wrong tap, or a misheard command, could cancel the trip for everyone. | **E2:** 3 **E3:** 3 | E2, E3 |
| P2-15 | H5 | **E2:** Page "Location shared feature" **E3:** Task 1 "Walking steps" screen and Task 3 "On the trip" screen. | **E2:** Button "End trip" **E3:** "Finish Walk" and "End trip" end the activity immediately, with no confirmation, right next to the help button. In contrast, "Cancel my spot" does ask "Are you sure?". | **E2:** It is not clear how will this page behave during the trip, most important it is not known what will happen if the button "End trip" is clicked before the actual end of the trip. **E3:** An accidental tap ends the walk or stops location sharing, and the confirmation pattern is not applied consistently. | **E2:** 3 **E3:** 3 | E2, E3 |
| P2-16 | H4 | Many pages | Button "Call ..." | Instead of a button "Call ..." to call someone, usually there is a phone icon next to the contact's icon to start the call. | 1 | E2 |
| P2-17 | H1 | Pages of voice modality | Microphone button | There is no visual indicator which let the user understand if the system is listening or not. | 3 | E2 |
| P2-18 | H4 | Pages of voice modality | Microphone button | Usually the button to activate the microphone is on the bottom of the screen, not in the upper part. | 1 | E2 |
| P2-19 | H10 | Pages of voice modality | Suggested messages | The suggested messages begin with "Say" which indicates the action of talking, but actually they are also selectable items, which is not specified so the user cannot know it. | 1 | E2 |
| P2-20 | H8 | Pages of voice modality | Screen layout and text density | Every voice screen simultaneously displays the full assistant transcript ("Step says"), the user's "Live Captions", and multiple "Say:" command prompts alongside maps or cards. This excessive amount of text clutters the interface and competes with the primary information, increasing cognitive load especially for elderly users. | 2 | E2 |
| P2-21 | H4 | Hamburger menu | Button "Switch to voice" | Since it is an option to switch from two modalities (touch <-> voice), it should be a toggle button, not a redirecting item. | 3 | E2 |
| P2-22 | H3 | Pages in touch mode such as"Request sent", "Request accepted", "Request from pensioneers", "Request detail page", "Outing details check in", "Location shared feature", "Outing Completed". Pages in voice mode such as "Teaching", "Matching student", "Request sent", "Invite friends 2", "Walk booked", "Directions", "Checked in" | Header of the page | In all the pages the button "back" and the "hamburger menu" are missing, reducing the flexibility of using these pages. | 4 | E2 |
| P2-23 | H4 | Most of the pages | Inferior navigation bar | In some beginning pages the navigation bar is displayed, but then in most of the pages it disappears. | 3 | E2 |
| P2-24 | H1 | Task 3 (touch), "Outing details" screens. | The outing is "confirmed when 5 join", but there is no deadline and no explanation of what happens if not enough people join. | Users cannot tell if the outing will really happen, so they cannot plan around it. | 3 | E3 |
| P2-25 | H1 | Task 2 (touch), "Request sent" screen. | The "Later" section shows "Confirmation Email or SMS would arrive" and "Just in app notification" in two boxes. It is not clear whether the user has to choose one or if it is only information, and it does not say when the answer will arrive. | Users do not know how or when they will learn if the request was accepted, so they may keep checking or miss the reply. | 2 | E3 |
| P2-26 | H2 | Task 1 (touch), "Check In" screen. | The big circle says "Check in – Say hello to the organizer". It is unclear whether tapping it notifies the organizer or whether the user has to greet them in person. | The label mixes a system action with a social action, so users cannot predict what will happen. | 2 | E3 |
| P2-27 | H3 | Task 3 (touch), "On the trip" screen. | "Location shared with Anna until the trip's end" cannot be paused or stopped, except by ending the whole trip. There is no step where the user agrees to share the location. | Users cannot take back control of sensitive data without giving up the activity. | 3 | E3 |
| P2-28 | H3 | Voice screens (Tasks 1–3). | There is no consistent way to undo, correct a wrongly understood command or go back. Only one screen has "Say: Back to start" and "Say: Menu" appears only on the first one. | Speech recognition makes mistakes, so users need a clear way out of a wrong path. | 3 | E3 |
| P2-29 | H4 | Task 1 ("Check In", "Walking"), Task 2 ("Skill exchange" main screen), Task 3 ("Outing day", "On the trip"). | "I need help" is the safety button in the walk screens, but in Skill Exchange it means "I want help from a student". There are also other versions: "Help", "I'm lost – help", "Emergency help". | The same label has two opposite meanings. Someone in trouble could open the wrong flow, or someone asking for tech help could start the safety flow. | 3 | E3 |
| P2-30 | H4 | Global navigation and screen titles. | The same features have different names: "TRIPS" in the bottom bar vs "Group Outings", "Outing" and "On the trip"; "SKILLS" vs "Skill Exchange", "Learn" and "Meetings". The bottom bar also changes with the role (HOME/WALKS/SKILLS/TRIPS/ME vs Home/Learn/Meetings/Me). | Inconsistent names and navigation make it hard to build a mental model of the app. | 2 | E3 |
| P2-31 | H4 | Task 1 (touch), "Propose a walk" and "Walk published" screens. | The time input uses Hour/Minute with AM/PM, but the rest of the app uses 24-hour times ("10:00", "9:15", "8:00"): for example the confirmation says "Tomorrow 10:00" which is ambiguous. | The formats do not match each other or the local convention, so users may choose the wrong time. | 4 | E3 |
| P2-32 | H5 | Task 1, "Help & Safety" screen. | "Call 112" and "Call my contact" start a call with a single tap. | Accidental emergency calls have a real cost. A short confirmation or an undo would help without slowing down real emergencies. | 2 | E3 |
| P2-33 | H6 | "Walk published" screen and global bottom navigation. | "My Plans" can be reached from some confirmation screens, but it is not in the bottom bar. | Users have to remember where their walks, outings and meetings are, instead of finding them in a fixed place. | 3 | E3 |
| P2-34 | H8 | Task 1 (touch), "You're in" screen. | "Show me the way", "Cancel my spot" and "Home" are three buttons with the same weight, stacked together, and the destructive one is in the middle. | With no visual hierarchy, the main action does not stand out and the risky one is easy to hit. | 2 | E3 |
| P2-35 | H10 | Whole app. | The only help I found is "How steps work" inside "Help & Safety". Pace levels, badges, phone bumping and the disclaimers are not explained anywhere, and there is no onboarding. | First-time users cannot find explanations of new concepts when they need them. | 4 | E3 |
| P2-36 | Non-heuristic (safety) | Task 2, whole skill-exchange flow. | The flow arranges in-person meetings between strangers, but no safety features are shown (report/block, sharing the meeting with the trusted contact, a "Help & Safety" route). They exist only for walks and outings. | It is one of the riskiest interactions in the app and it has the least protection. | 3 | E3 |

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

## 2. Selected Paper Prototype

**Selected: Prototype 1 – Classic smartphone app (touch).** Prototype 2 is dropped, including its voice-assistant modality. Voice stays only as an input option, like in messaging apps. For example, when the user searches or writes a message, they can type or tap the mic to speak or record a voice message. Some of P2's touch features are moved into P1 (see 2.2).

### 2.1 Why we chose it

- **Fewer serious problems.** P1 has 1 major violation out of 23 and none catastrophic. P2 has 17 major or catastrophic violations out of 36.
- **The voice assistant added problems instead of solving them.** Six P2 violations come from controlling the whole app by voice (P2-17, P2-18, P2-19, P2-20, P2-21, P2-28) such as no listening indicator, no way to correct a misheard command, cluttered screens and a confusing modality switch. Using voice control in public can be harder because of surrounding noise too.
- **Voice is still useful for input.** Typing is the hardest input for many older users (P1-18). So we keep voice only where it replaces typing, in search and in messages. The user can always see and edit what was understood.
- **Two modalities doubled the consistency problems.** Keeping touch and voice aligned (same shortcuts, same names, same navigation) caused several of P2's H4 and H7 violations (P2-13, P2-21, P2-30). H4 alone has 13 violations in P2 against 4 in P1.
- **Familiar patterns.** A touch app with a mic button next to text fields works like the messaging apps that most smartphone users already know.

### 2.2 Features moved from Prototype 2

P2's touch screens already contained solutions to several of P1's violations. We move these features into the hi-fi prototype, and we fix the violations that the evaluators found in them:

| Feature from P2 (touch) | How we integrate it into P1 | P1 violations it solves |
| --- | --- | --- |
| "Who's coming" + "Call organiser" in the walk flow | Add an organiser row (phone icon) to the Joined / Getting there / Checked in screens. It also offers quick messages ("I'm running late", "I can't find the group") plus typing or recording a voice message. | P1-11 |
| "Are you sure?" when cancelling a walk spot, and a "Cancel exchange" option on accepted requests | Use one confirmation dialog for every destructive action. Add "Change or cancel" to accepted exchanges and confirmed trips. | P1-06, P1-08, P1-14, P1-16 |
| Help & Safety page | Becomes a "Safety" tab with one emergency button, one trusted-contact button (each with a short confirmation) and safety tips for skill exchanges. | P1-21 |
| My plans (all walks, meetings and outings) | Becomes a tab in the bottom bar. | P1-17 |
| "Whole group" invite (from voice: "Say: whole group") | Becomes a "Select my whole walking group" checkbox at the top of the invite list. | – (speeds up T3) |

### 2.3 Voice: what we keep and what we remove

| Voice feature | In the hi-fi prototype |
| --- | --- |
| Voice search in Day trips (P1) | **Kept.** A mic button inside the search field lets the user type or speak. While listening, the button pulses and says "Listening…". The recognised words appear in the field so they can be edited, and "Try again" is always there. (P1-07, P2-17, P2-28) |
| Messages to the organiser or the student | **Added.** Every message field offers quick replies, typing, or holding the mic to record a voice message, like in messaging apps. The same mic can be used to say the meeting place. (P1-11, P1-18, P2-08) |
| "Ask: Is there a walk coming soon?" button, mic tab in the bottom bar | **Removed.** The "Starting soon near you" card answers this question, and the bottom bar gets labelled tabs instead. |
| "Read it to me" / "Hold phone to your ear" | **Removed** (P1-03). Readability is handled with large text and high contrast. |
| Shake-phone shortcut | **Removed** (P1-13). |

## 3. Interactive Prototype (Figma)

The two screens come from the selected Prototype 1 (classic app), redesigned with the evaluation fixes applied.

**Public link:** [Step-by-Step – Figma prototype](https://www.figma.com/design/VTlj42Jre3FMQLXEVtnrZS/Step-by-Step-%E2%80%93-Hi-fi-screens--Group-Stars-?node-id=2-73&t=3bK8vnQRL5mbPtcT-1)

Before handing in, open the link in a private window to check that it works without logging in (Share → "Anyone with the link can view").

| # | Screen | What it shows / which violations it addresses |
| --- | --- | --- |
| 1 | Home | One main "Starting soon near you" walk card, two cards for Skill exchange and Day trips, and a labelled bottom bar Home · My plans · Safety · Profile. No voice button, no shake shortcut. (P1-05, P1-13, P1-17, P1-19) |
| 2 | Walk Details | The same labels as Home ("Starts / Distance / Pace"), one large "Join this walk" button, an organiser row with a phone icon, and the bottom bar and Back button still visible. (P1-03, P1-05, P1-09, P1-11) |

## 4. Plan for the Hi-Fi Prototype

The hi-fi prototype will be a touch app covering T1–T3, with voice as an input option for search and messages, and the features moved from P2 (Section 2.2). The fixes are listed below, highest severity first, with IDs referring to Sections 1.1 (P1) and 1.2 (P2). Every P1 violation is fixed or removed: Section 4.1 covers the P1 violations we fix, and Section 4.3 lists the two that disappear with removed features. Section 4.2 covers only the P2 violations that were reported on the features we move from P2 into P1 (Section 2.2); no other P2 violation is fixed, because the rest of P2 is not carried over.

### 4.1 Planned fixes for Prototype 1 violations

| Priority | P1 violation | Planned fix |
| --- | --- | --- |
| High | P1-05 Navigation disappears | A Back button and the labelled bottom bar (Home · My plans · Safety · Profile) appear on every screen of every flow, with the same bar for retirees and students. |
| High | P1-23 Address exposed | Offer details show only the neighbourhood. The exact address is shared with both sides only after the exchange is accepted. |
| High | P1-21 Skill-exchange guidance and safety | Add a "How an exchange works" card, safety tips (meet in a public place first, tell someone), "Share this meeting with my trusted contact", and report/block. |
| High | P1-07 Voice search | Mic button inside the search field, at the same place as in messaging apps. While listening it pulses and says "Listening…". The recognised words appear in the field, where they can be edited, with "Try again" and the keyboard always available. |
| High | P1-14, P1-16 Unconfirmed actions | Use the "Are you sure?" screen (moved from P2) for End my walk, Withdraw request and every Cancel action. |
| High | P1-15 "We've met – confirm" | Rename it "Mark meeting as done". It becomes active only after the meeting time. |
| High | P1-06, P1-08 No cancel / change | Add "Change or cancel" to accepted exchanges and confirmed trips. The other people are notified automatically. |
| High | P1-11 No contact during walks | Add the "Who's coming" list with "Call organiser" (moved from P2). Messages can be a quick reply, typed text or a recorded voice message. |
| High | P1-17 Unlabelled icons | Every bottom-bar icon gets a text label, and My plans (moved from P2) becomes a fixed tab. |
| High | P1-19 Crowded Home | Home keeps one primary card plus two secondary cards, with fewer tap targets and more spacing. |
| Medium | P1-01 Selected state | The active toggle half or filter chip gets a filled colour and a check mark. The evaluator noted this may come from the low fidelity of the paper prototype; the hi-fi version will show it. |
| Medium | P1-02 Request status | "See reply" appears only after the other person answers. Until then, the screen shows only "Waiting for Anna's reply". |
| Medium | P1-04 Rating | Ask a clear question with labelled options: "How was the pace?" → Too slow / Just right / Too fast, and "How was the walk?" → a 5-point scale with word labels instead of faces. |
| Medium | P1-10 Check-in | One method only: a big "I'm here – check in" button, which notifies the organiser, followed by a clear "Checked in" state. |
| Medium | P1-12 Naming | One vocabulary across roles and screens: Walks, Skill exchange, Day trips, My plans. Both roles share the same skill categories (Cooking, Crafts & knitting, Tech help, Stories & company, Other). |
| Medium | P1-18 Choosing a place | Offer tappable suggestions ("At my home", "Nearby café", "Library") with a small map preview, plus a text field where the user can type or use the mic. |
| Medium | P1-20 Error states | Design the empty and error states: voice not understood ("Sorry, I didn't catch that – try again or type"), no walks nearby, no trips found (with suggestions), request declined ("Find another student"). |
| Low | P1-09 Different labels | Use "Starts / Distance / Pace" everywhere. |
| Low | P1-22 Inconsistent data | Drawing error, not a design issue. The hi-fi prototype will use consistent names and dates. |

### 4.2 Planned fixes for the features moved from Prototype 2

When we move a feature from P2 into P1, we also fix the problems the P2 evaluators found on that same feature, so it does not bring its P2 violations with it. Only these P2 violations are fixed.

| Moved feature (Section 2.2) | P2 violation reported on it | Planned fix |
| --- | --- | --- |
| "Who's coming" + "Call organiser" | P2-16 "Call …" is a text button instead of a phone icon | A phone icon next to the organiser's name, with the label "Call". |
| Quick messages to the organiser (from P2's "Send message" page) | P2-08 Only predefined messages, no free text | Quick replies, plus typing or recording a voice message. |
| Help & Safety page | P2-05 "Emergency" and "Trusted contact" appear twice | Each appears only once, as a clearly labelled button. |
| Help & Safety page | P2-32 "Call 112" and "Call my contact" call with a single tap | A 3-second countdown with "Cancel" before the call starts, so it stays fast but a mis-tap can be stopped. |
| Help & Safety page (the button that opens it) | P2-29 "I need help" means "emergency" in walks but "I want to learn" in skill exchange | The button is always called "Safety", red and in the same place. The skill exchange toggle becomes "I can teach / I want to learn". |
| My plans | P2-33 "My Plans" is not in the bottom bar | My plans becomes a fixed tab in the bottom bar. |
| "Whole group" invite | P2-13 Friends must be selected one by one in touch mode | A "Select my whole walking group" checkbox at the top of the invite list. |

### 4.3 Resolved by removing features

| Violations | Why they no longer apply |
| --- | --- |
| P1-03 | Both audio options ("Read it to me", "Hold phone to your ear") are removed. |
| P1-13 | The shake shortcut is removed. |