# SnagList: Stakeholders and Requirements

**Version:** 0.1 (draft)
**Date:** November 2026
**Stage:** 2, following the [Vision](README.md#vision)

---

## 1. About this document

The vision explains why SnagList should exist. This document is about what it actually has to do. We start with the people involved, introduce personas and their scenarios, and then list the requirements in a form we can refer back to when we get to use cases, design, and testing.

Every requirement has an ID (FR for functional, NFR for non-functional), so later documents can point to it. Priorities use MoSCoW:

- **Must:** the first version is useless without it
- **Should:** important, but we could ship a week later without it
- **Could:** nice to have if time allows
- **Won't:** deliberately left out of this version (see section 7)

This is a draft. Some decisions are still open, and we've listed those at the end instead of guessing.

---

## 2. Stakeholders and users

| Stakeholder | Who they are | What they want | What goes wrong today |
|---|---|---|---|
| **Contractor** | Owner of a small building or renovation business, often a team of one plus regular subcontractors. Pays for SnagList. | Finish jobs on time, get the final payment, stop arguing about what was or wasn't agreed | Defects live in a notebook, a camera roll, and five WhatsApp chats. Things get forgotten, and the contractor ends up driving back to the site for small fixes. |
| **Subcontractor** | Tiler, electrician, plumber, painter, and so on. Works for several contractors at once. | A clear list of what they personally need to fix, where, and by when | Gets vague messages like "fix the socket in the kitchen" with no photo, and finds out about extra items on the last day |
| **Client / homeowner** | The person who ordered the work and holds back the final payment until they're happy | To see progress without chasing anyone, and to be sure nothing was quietly skipped | Has to keep their own list and keep asking "is it done yet?" |
| **Inspector / architect** *(optional)* | Appears on bigger jobs or where a formal handover is required | A tidy record of defects and how each one was resolved | Receives a pile of photos and has to reconstruct the story |
| **SnagList team** | Us: developers and administrators of the service | A system that is cheap to run and easy to support | — |

A few things stood out when we wrote this table:

- Only the contractor pays, but the subcontractor and the client decide whether the product feels easy or annoying. If they have to install an app or create an account, many of them simply won't.
- Subcontractors are not loyal to one contractor. One tiler might get links from three different SnagList users in the same week, and that has to stay simple for them.
- The client is not technical, and is often a little suspicious. Their view should be read-only and calm, not a dashboard.

---

## 3. Personas and scenarios

The stakeholder table describes roles. To design for real people, we made one persona for each of the three main roles. They're invented, but each is put together from the kind of people we expect to use SnagList, and we'll adjust them after talking to real contractors.

The inspector or architect from section 2 doesn't get a persona yet. They only appear on bigger jobs, and the first version mostly serves them through the handover report.

### 3.1 Persona: Marek, the contractor

| | |
|---|---|
| **Age** | 41 |
| **Location** | Kraków |
| **Business** | Runs a small renovation company on his own. Works with about six regular subcontractors and usually has two or three apartments on the go. |
| **Tech comfort** | Medium. Uses WhatsApp, Google Maps, and his bank's app every day. Has tried a couple of "construction apps" that a friend recommended and gave up on both within a week. |
| **Devices** | Android phone, a laptop at home that he uses in the evenings for quotes and invoices |
| **Goals** | Finish jobs on schedule, get paid in full, and stop spending evenings chasing people |
| **Frustrations** | Forgetting small items until the client points them out. Driving across the city to check a fix that turns out not to be done. Arguments at handover about things he "never mentioned." |

> "I don't need another system. I need to stop losing track of the little things at the end."

**Scenario: the final walkthrough**

Marek is two weeks away from handing over a two-bedroom apartment on Długa Street. On Saturday morning he walks through it with the owner, Anna.

Before they start, he opens the project on his phone. He set it up on Monday evening: the address, Anna's name, and one area per room, with the floor plan the architect sent him (FR-02, FR-03, FR-04). In the bathroom Anna points at a chipped tile next to the bathtub. Marek taps the spot on the floor plan, takes a photo, and types "replace chipped tile next to bathtub" (FR-07, FR-08, FR-09). He picks Tomasz, his regular tiler, from his saved list and sets the deadline to Friday (FR-06, FR-15). The whole thing takes less than a minute, so they keep walking.

By the end there are 27 items across five subcontractors. Each of them gets a message with a link before Marek has even left the building (FR-16, FR-25).

On Wednesday his phone tells him Tomasz has marked three items as fixed (FR-26). Marek looks at the after photos during his lunch break. Two are clearly fine, so he closes them. The third shows new grout in the wrong colour, so he reopens it with a comment: "grout should be light grey, not white" (FR-20). He doesn't need to drive over to check.

On Thursday evening he filters the list to see only overdue items (FR-13). One is the electrician's. He calls him, and it's done the next morning.

### 3.2 Persona: Tomasz, the subcontractor

| | |
|---|---|
| **Age** | 34 |
| **Trade** | Tiler, self-employed |
| **Work** | Takes jobs from four or five different contractors, often two sites in the same day |
| **Tech comfort** | Comfortable with his phone, but has no patience for anything that needs a password or an app install. Usually has dusty or wet hands on site. |
| **Devices** | iPhone with a cracked screen |
| **Goals** | Know exactly what he has to fix and where, do it in one visit, and get the next job from the same contractor |
| **Frustrations** | Messages like "fix the corner in the bathroom" with no photo. Finding out about an extra item on the last day. Being blamed for damage another trade caused. |

> "Send me a photo and tell me which room. That's all I need."

**Scenario: fixing items between jobs**

On Saturday afternoon Tomasz gets a message: "Marek Nowak has assigned you 4 items at Długa 14. Deadline: Friday." He taps the link. There's no login screen, just his four items, each with a photo, the room, and a pin on the floor plan (FR-16). He can't see the other subcontractors' items, which he doesn't care about anyway (NFR-07).

He sees that two items need the same grout, so he buys it on Monday on the way to another site. On Tuesday he spends two hours at the apartment and fixes three items. For each one he taps "Mark as fixed", and the app asks him for an after photo before it lets him continue (FR-17).

The fourth item, a cracked tile behind the washing machine, can't be fixed until the machine is moved. He leaves a comment: "need the washing machine moved first, will come back Thursday" (FR-18). This way Marek knows why it's still open, without a phone call.

On Wednesday he gets another message: one of his fixes has been reopened because of the grout colour (FR-25). He reads Marek's comment, takes the right grout with him on Thursday, and fixes both remaining items in one visit. The day before the deadline he would have got a reminder (FR-27), but he's already done.

### 3.3 Persona: Anna, the client

| | |
|---|---|
| **Age** | 36 |
| **Occupation** | Works in marketing at a large company in Kraków |
| **Situation** | Bought her first apartment and is paying for a full renovation. Lives with her parents until it's finished, so every week of delay matters. |
| **Tech comfort** | High. Uses lots of apps, but has no idea how construction works and no time to learn. |
| **Devices** | iPhone, work laptop |
| **Goals** | Move in on time, be sure nothing was skipped, and only pay the final invoice when she's happy |
| **Frustrations** | Not knowing what's happening without calling Marek. Feeling she has to keep her own list "just in case." Worrying that if she signs too early, problems won't get fixed. |

> "I don't want to nag him every day. I just want to know where things are."

**Scenario: following progress and signing off**

After the Saturday walkthrough, Marek sends Anna a link to the project. That evening she opens it on her phone and sees all 27 items with photos, and "0 of 27 closed" at the top (FR-21). For the first time, she feels she doesn't need to keep her own notes.

On Wednesday evening she checks again: 21 of 27 closed. She opens a few items and compares the before and after photos. On the kitchen backsplash she isn't sure the new tile matches, so she leaves a comment asking Marek to double-check (FR-22). She can comment, but she can't close or reopen anything herself, which she's fine with.

The next Saturday Marek messages her that everything is closed. He generates the handover report and sends it to her (FR-23). She walks through the apartment with the PDF open on her phone, checks a few items in person, and signs it on the screen (FR-24). Marek sends the final invoice that afternoon, and Anna pays it the same weekend, knowing there's a dated record of every fix.

### 3.4 Scenario: when something goes wrong

Not every job goes smoothly, so we also wrote down a scenario about a dispute.

Three weeks after handover, Anna messages Marek. There's a crack in the bathroom grout, and she says it was there before and never fixed. Marek opens the archived project (FR-05). The item for that wall shows the original before photo, Tomasz's after photo from Thursday, Marek's verification, and Anna's signature on the report, each with a date and time that nobody can change (FR-29, FR-30).

The photos show the grout was intact at handover, so the crack is new, probably from the building settling. Marek sends Anna the item, and because the record is clear, they calmly agree he'll fix it as a warranty repair instead of arguing about whose fault it is.

This scenario is the reason the history log is a *Must* and why records are kept after a project is archived (NFR-09).

### 3.5 How the scenarios connect to the requirements

| Scenario | Main requirements it exercises |
|---|---|
| Marek: final walkthrough | FR-02, FR-03, FR-04, FR-06, FR-07, FR-08, FR-09, FR-13, FR-15, FR-16, FR-20, FR-25, FR-26 |
| Tomasz: fixing items between jobs | FR-16, FR-17, FR-18, FR-25, FR-27, NFR-02, NFR-07 |
| Anna: following progress and signing off | FR-21, FR-22, FR-23, FR-24 |
| When something goes wrong | FR-05, FR-29, FR-30, NFR-09 |

If a requirement in section 4 doesn't appear in any scenario, we should ask whether it really belongs in the first version.

---

## 4. Functional requirements

### 4.1 Accounts and projects

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | A contractor can sign up with an email address or phone number and log in. | Must |
| FR-02 | A contractor can create a project with a name, address, and optional client name. | Must |
| FR-03 | A contractor can split a project into areas (rooms, floors, or zones) and name them. | Must |
| FR-04 | A contractor can upload a floor plan (image or PDF) for an area. | Should |
| FR-05 | A contractor can archive a finished project. Archived projects stay readable but can't be edited. | Should |
| FR-06 | A contractor can keep a list of regular subcontractors (name, trade, phone or email) to reuse across projects. | Should |

### 4.2 Defect items

| ID | Requirement | Priority |
|---|---|---|
| FR-07 | A contractor can create a defect item with a short title, an optional description, an area, and at least one photo. | Must |
| FR-08 | Photos can be taken directly with the phone camera from inside the app, not only uploaded from the gallery. | Must |
| FR-09 | If the area has a floor plan, the contractor can place a pin on it to mark the defect's exact position. | Should |
| FR-10 | Each item has one of these statuses: *Open, Assigned, Fixed, Verified, Reopened, Closed*. | Must |
| FR-11 | Only allowed status changes are possible (for example, a subcontractor can't mark their own fix as *Closed*). The full set of transitions will be specified in the state diagram in stage 3. | Must |
| FR-12 | A contractor can edit or delete an item while it is still *Open*. After that, changes are recorded in the item's history rather than overwriting it. | Must |
| FR-13 | The contractor can filter the item list by status, area, subcontractor, and overdue items. | Must |
| FR-14 | Items can be shown as coloured pins on the floor plan, with the colour showing status. | Could |

### 4.3 Assigning work to subcontractors

| ID | Requirement | Priority |
|---|---|---|
| FR-15 | A contractor can assign an item to one subcontractor and set a deadline. | Must |
| FR-16 | Each subcontractor receives a personal link for the project. Opening it shows only the items assigned to them, without creating an account. | Must |
| FR-17 | A subcontractor can mark an item as *Fixed* and must attach at least one "after" photo when doing so. | Must |
| FR-18 | A subcontractor can leave a comment on an item (for example, "need the client to choose a grout colour"). | Should |
| FR-19 | A contractor can reassign an item to a different subcontractor. The previous assignee loses access to it. | Should |

### 4.4 Verification, client view, and sign-off

| ID | Requirement | Priority |
|---|---|---|
| FR-20 | A contractor can review a *Fixed* item and either close it or reopen it with a required comment explaining why. | Must |
| FR-21 | A contractor can share a read-only client link showing overall progress (for example, "21 of 27 closed") and the list of items with photos. | Must |
| FR-22 | The client can comment on an item but can't change its status. | Should |
| FR-23 | When all items are closed, the contractor can generate a handover report (PDF) listing every item with its before and after photos and dates. | Must |
| FR-24 | The client can sign the handover report on screen. The signature, date, and time are stored with the report. | Should |

### 4.5 Notifications

| ID | Requirement | Priority |
|---|---|---|
| FR-25 | A subcontractor is notified when an item is assigned to them or reopened. | Must |
| FR-26 | The contractor is notified when an item is marked *Fixed*. | Must |
| FR-27 | Everyone with an assigned item gets a reminder one day before its deadline and another when it becomes overdue. | Should |
| FR-28 | Notifications can be sent by email, SMS, or Telegram. The contractor chooses the default channel per subcontractor. | Should (email: Must) |

### 4.6 History and records

| ID | Requirement | Priority |
|---|---|---|
| FR-29 | Every change to an item (creation, assignment, status change, comment, new photo) is recorded with who did it and when. | Must |
| FR-30 | History entries can't be edited or deleted by any user. | Must |
| FR-31 | A contractor can export a project's items and history to CSV. | Could |

---

## 5. Non-functional requirements

| ID | Category | Requirement | Priority |
|---|---|---|---|
| NFR-01 | Usability | A contractor using SnagList for the first time can create a project and log their first defect in under 5 minutes, without a tutorial. | Must |
| NFR-02 | Usability | A subcontractor can open their link and mark an item as fixed in under 1 minute, on first use. | Must |
| NFR-03 | Usability | All main screens work one-handed on a phone screen of 360 px width or more. | Must |
| NFR-04 | Performance | An item list of up to 200 items loads in under 3 seconds on a mobile 3G connection. | Should |
| NFR-05 | Reliability | If the connection drops while a defect is being created, the entered text and photo are not lost and are sent once the connection returns. | Should |
| NFR-06 | Security | Share links contain a random token that can't realistically be guessed, and the contractor can revoke any link at any time. | Must |
| NFR-07 | Security | Users only ever see data from projects they belong to. A subcontractor's link never reveals other subcontractors' items or the contractor's other projects. | Must |
| NFR-08 | Privacy | Personal data is processed in line with GDPR. A contractor can delete their account and all its data. | Must |
| NFR-09 | Data retention | Projects, photos, and history are kept for at least 3 years after archiving, to cover typical warranty periods. | Should |
| NFR-10 | Storage | Photos are compressed on upload to a reasonable size (around 1 MB) while staying clear enough to see small defects. | Should |
| NFR-11 | Availability | The service is available 99.5% of the time, measured monthly. | Should |
| NFR-12 | Localisation | The interface supports English and Polish, and can be extended with more languages without code changes. | Should |
| NFR-13 | Compatibility | Works in the current versions of Chrome, Safari, Firefox, and Samsung Internet, on both Android and iOS. | Must |

---

## 6. Constraints and assumptions

### Constraints

- The first version is a **web application** that works well in a mobile browser. We are not building native iOS or Android apps.
- The project is built by a small student team within one semester, so scope has to stay modest.
- Hosting and third-party services (SMS especially) must stay within a small budget, which is one reason email is the only *Must* channel.
- Data is stored in the EU because of GDPR and because our first likely users are in Poland.

### Assumptions

- Contractors and subcontractors have a smartphone with a camera and mobile internet, at least some of the time on site.
- A contractor usually has no more than 5 active projects and 200 items per project. If this turns out to be wrong, NFR-04 needs revisiting.
- Subcontractors are willing to tap a link and take a photo, but not to install an app or create an account. This is the most important assumption in the document, and we plan to test it by talking to real contractors.
- Clients are fine with signing a handover report on screen rather than on paper.

---

## 7. Out of scope for the first version

We've deliberately left these out. They come up naturally when you think about construction software, so we're writing them down to stop scope creep.

- Invoicing and payments
- Scheduling of the whole construction project (Gantt charts, material orders)
- Native mobile apps
- Offline mode beyond what NFR-05 covers
- Integrations with large construction platforms or BIM models
- Subcontractor ratings or a marketplace for finding subcontractors

---

## 8. Open questions

- Should the client be able to create defect items themselves, or only comment? Allowing it is more honest, but contractors may not like it.
- Do we need several contractor accounts per company (for example, an owner and a site manager) in the first version, or is one login per business enough?
- Is a signature drawn on screen legally meaningful enough for a handover in Poland, or should it be treated only as confirmation?
- Which notification channel do subcontractors actually read? WhatsApp would probably win, but its business API is expensive and has approval requirements.

We'll come back to these after talking to a few contractors and before stage 3 (use cases and UML models).
