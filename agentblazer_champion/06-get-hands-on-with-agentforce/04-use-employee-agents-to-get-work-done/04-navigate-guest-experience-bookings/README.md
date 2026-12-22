# Navigate Guest Experience Bookings

> [!NOTE]
>
> Section 4 of 4 · Module [Use Employee Agents to Get Work Done](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done) · original page: [Navigate Guest Experience Bookings](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done/navigate-guest-experience-bookings)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on scenario in the Coral Cloud Resorts app. You use the General Agent (an employee agent in the Agentforce panel) to find a guest's Experience bookings, cancel one, and book a replacement session. The guest is Miko Mistumi in Room 324. His eldest daughter would get seasick on the Coral Bay Cruise, so you swap it for the Magical Aquarium Tunnel Tour. The unit takes about 10 minutes and must be done in a new custom Agentforce Playground, which expires. Finish the unit before the org expires, or you lose your work and have to start over.

---
---

[↩️ Back to **Use Employee Agents to Get Work Done**](../README.md) · [⬅️ Previous **3️⃣ Solve the Case of the Missing Diaper Bag**](../03-solve-the-case-of-the-missing-diaper-bag/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Learning objectives

- Use an agent to locate a guest's Experience bookings.
- Use an agent to cancel an Experience booking.
- Use an agent to book a new Experience session.

### 2. Scenario background

- Miko Mistumi, a guest in Room 324, shows you his reservation calendar. His wife booked the Coral Bay Cruise, and it would make their eldest daughter seasick.
- The family wants an ocean-related activity that is more landlocked, for tomorrow afternoon. The daughter loves the ocean and fish.
- You show Miko other ocean-related experiences and give him brochures while you cancel the cruise booking. He picks the Magical Aquarium Tunnel Tour.

### 3. Find and cancel the booking

- In the Coral Cloud Resorts app, open the Agentforce panel.
- Expand the Select Agent menu with the arrow next to Customer Service Agent. Choose General Agent, then click Select. Check that the right agent is selected.
- Prompt: `Show me the experience bookings for Miko Mistumi.` The agent lists three experiences booked for the family. Your order may differ.
- Click the Booking Record Number `B-00107923` for the 2:30 PM Coral Bay Cruise session. The Booking Details page opens on the left.
- Prompt: `Please cancel the booking tied to this session.` The agent confirms the cancellation.
- After cancellation, the Status field (in the Agentforce panel and in Booking Details) shows Canceled, and the Is Canceled checkbox is checked.

### 4. Book the new session

- Prompt: `What is the next available Magical Aquarium Tunnel Tour session for 5 people?` The agent shows a session at the same time as the cancelled one and asks if you want to book it.
- Prompt: `Yes, book it for Miko Mistumi's family.` The agent confirms the booking was created.
- Click the new booking number `B-00107924` in the Agentforce panel to see the new Booking Details for the Magical Aquarium Tunnel Tour.

### 5. Wrap up and takeaway

- Employee agents handle routine tasks, so staff can spend more time on guests and on work that matters.
- Complete the challenge to earn the badge (+500 points). This is a hands-on challenge in your own Agentforce Playground.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| General Agent | The employee agent you select in the Agentforce panel to find, cancel and book Experience bookings in this unit. |
| Agentforce panel | The panel in the Coral Cloud Resorts app where you chat with the agent and see its responses and booking links. |
| Experience booking | A guest's reservation for a resort activity session, identified by a Booking Record Number such as `B-00107923`. |
| Is Canceled | A checkbox on the booking that is checked when the booking is canceled. The Status field also shows Canceled. |
| Agentforce Playground | A time-limited custom org used to complete the badge. If it expires before you finish, you lose your work. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three learning objectives.
- [ ] Select General Agent from the Select Agent menu, then click Select.
- [ ] Prompt the agent to show Miko Mistumi's experience bookings.
- [ ] Open booking B-00107923 and ask the agent to cancel it.
- [ ] Check that Status is Canceled and Is Canceled is checked.
- [ ] Ask for the next available Magical Aquarium Tunnel Tour session for 5 people, then confirm the booking.
- [ ] Open the new booking B-00107924.
- [ ] Finish the challenge before the Agentforce Playground expires.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which agent do you select in the Agentforce panel for this unit's tasks?

- [ ] A. Customer Service Agent
- [x] **B. General Agent** ✅
- [ ] C. Booking Bot
- [ ] D. Concierge Agent

**Answer:** B

> [!TIP]
>
> **Why:** The steps say to expand the Select Agent menu, choose General Agent, and click Select. Customer Service Agent is the default that you switch away from.

### Question 2

Why does Miko want to cancel the Coral Bay Cruise?

- [ ] A. It is too expensive
- [ ] B. It is fully booked
- [x] **C. His eldest daughter would get seasick** ✅
- [ ] D. The session time conflicts with dinner

**Answer:** C

> [!TIP]
>
> **Why:** The cruise would make his eldest daughter seasick, so the family needs something more landlocked.

### Question 3

What is the Booking Record Number of the cancelled Coral Bay Cruise session?

- [x] **A. B-00107923** ✅
- [ ] B. B-00107924
- [ ] C. B-00107925
- [ ] D. B-00324

**Answer:** A

> [!TIP]
>
> **Why:** The 2:30 PM Coral Bay Cruise booking is `B-00107923`. `B-00107924` is the new Magical Aquarium Tunnel Tour booking. Room 324 is Miko's room number, not a booking.

### Question 4

After the agent cancels the booking, what indicates the cancellation?

- [x] **A. The Status field shows Canceled and the Is Canceled checkbox is checked** ✅
- [ ] B. The record is deleted from the system
- [ ] C. The Status field shows Pending
- [ ] D. Only the Agentforce panel changes

**Answer:** A

> [!TIP]
>
> **Why:** The Status field updates to Canceled in both the panel and Booking Details, and Is Canceled is checked. The record is not deleted.

### Question 5

Which prompt is used to check availability for the replacement activity?

- [ ] A. Book the Magical Aquarium Tunnel Tour now
- [x] **B. What is the next available Magical Aquarium Tunnel Tour session for 5 people?** ✅
- [ ] C. Show me all cruises
- [ ] D. Cancel the Aquarium booking

**Answer:** B

> [!TIP]
>
> **Why:** You ask for the next available session for 5 people. The agent then offers a session at the same time as the cancelled one.

### Question 6

What is the new booking number for the Magical Aquarium Tunnel Tour?

- [ ] A. B-00107923
- [x] **B. B-00107924** ✅
- [ ] C. B-00107922
- [ ] D. B-00107930

**Answer:** B

> [!TIP]
>
> **Why:** The new booking is `B-00107924`, which you open from the Agentforce panel.

### Question 7

Which are learning objectives of this unit? Select all that apply.

- [x] **A. Locate a guest's Experience bookings** ✅
- [x] **B. Cancel an Experience booking** ✅
- [x] **C. Book a new Experience session** ✅
- [ ] D. Build a custom agent with Agentforce Builder

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit covers locating, cancelling and booking Experience sessions with an agent. Building a custom agent is not covered.

### Question 8

What happens if your Agentforce Playground expires before you finish the badge?

- [ ] A. Your progress is kept for 30 days
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. The badge is awarded automatically
- [ ] D. You can keep working in a different org

**Answer:** B

> [!TIP]
>
> **Why:** The unit warns that if you don't complete all units before the org expires, you lose access to your work and must start over.

### Question 9

After the agent shows the available session, what do you tell it to complete the booking?

- [x] **A. Yes, book it for Miko Mistumi's family.** ✅
- [ ] B. Cancel the booking tied to this session.
- [ ] C. Show me the experience bookings.
- [ ] D. Refresh the page.

**Answer:** A

> [!TIP]
>
> **Why:** The agent asks if you want to book the session. Replying `Yes, book it for Miko Mistumi's family.` creates the booking.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | A, B, C |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Navigate Guest Experience Bookings](https://trailhead.salesforce.com/content/learn/modules/use-employee-agents-to-get-work-done/navigate-guest-experience-bookings)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Use Employee Agents to Get Work Done**](../README.md) · [⬅️ Previous **3️⃣ Solve the Case of the Missing Diaper Bag**](../03-solve-the-case-of-the-missing-diaper-bag/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
