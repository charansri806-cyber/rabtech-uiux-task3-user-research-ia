# rabtech-uiux-task3-user-research-ia
Foundational user research summary, 2 detailed user personas, emotional user journey map, and structured information architecture (site map) for an EdTech Student Portal — RabTech Academy UI/UX Internship Task 3.
# rabtech-uiux-task3-user-research-ia

Foundational user research summary, **2 detailed user personas**, **user journey map** (touchpoints & emotional curve), and **structured Information Architecture (Site Map)** — **RabTech Academy UI / UX Design & Systems Internship Task 3**.

---

## 1. Problem Statement & Research Summary

* **Product Domain:** EdTech Student Portal (*CampusFlow — Unified Academic & Career Hub*)
* **Problem Statement:** College students juggling coursework, attendance tracking, assignments, exam schedules, and placement prep currently have to switch between 4–5 disconnected platforms (LMS, WhatsApp groups, email, PDF notices, and exam portals). As a result, they miss deadlines, feel overwhelmed by scattered information, and struggle to track their actual progress toward exams or internships.
* **Research Method (Foundational):**
  * Reviewed common student workflows across academic portals and mobile LMS apps.
  * Mapped key friction points around *mobile accessibility*, *deadline visibility*, *file submission confirmation*, and *attendance/grade tracking*.
* **Core Insights:**
  1. Students check their portal primarily on **smartphones** between classes (quick 30–60 second checks).
  2. **Actionable alerts** (e.g., *"Assignment due in 6 hrs"*) matter far more than static course catalogs.
  3. Students need a **single source of truth** that connects *Courses → Assignments → Attendance → Career Readiness*.

---

## 2. User Personas

### Persona 1: Ananya Rao — The Focused Undergraduate
* **Demographics:** 20 years old | 3rd Year B.Tech (CSE) | Tier-2 City, India | Commutes daily by bus
* **Technical Proficiency:** **High** (fluent with mobile apps, Notion, GitHub, Figma, and AI tools; expects fast, responsive UI)
* **Primary Goals:**
  * Check upcoming assignment deadlines and attendance percentage in under 30 seconds.
  * Submit project deliverables cleanly and get immediate confirmation.
  * Track skill badges, certificates, and internship prep alongside semester grades.
* **Pain Points:**
  * Important exam notices get buried inside long PDF circulars and WhatsApp groups.
  * Desktop-first portals break on her phone during her commute.
  * No clear dashboard showing what is *Urgent*, *In Review*, or *Completed*.

---

### Persona 2: Rajesh Kumar — The Working Final-Year Student
* **Demographics:** 22 years old | Final Year BCA | Balances part-time freelance/intern work with exams
* **Technical Proficiency:** **Medium** (comfortable with WhatsApp, Google Drive, and standard web portals; prefers simple, uncluttered layouts with zero jargon)
* **Primary Goals:**
  * Quickly see pending backlog/regular exam fees, download hall tickets, and check recorded lectures.
  * Avoid missing mandatory submissions while working on tight schedules.
  * Reach academic support or mentors immediately if a payment or upload fails.
* **Pain Points:**
  * Gets anxious when portals don't show clear status after uploading an assignment or paying fees.
  * Struggles to navigate nested menus with vague labels (*"Academics → Misc → Forms"*).
  * Loses track of deadlines when notifications aren't grouped by priority.

---

## 3. User Journey Map (Touchpoints & Emotional Curve)
*Scenario: **Discovering an upcoming assignment, completing it, and submitting it on mobile***

| Stage | User Action | Touchpoint | Thought / Quote | Emotion (1–5) | Pain Point / Opportunity |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Awareness** | Gets notified about a new assignment due this week. | Push Notification / WhatsApp | *"Wait, when is this due? I hope it's not tonight."* | 😐 **3 / 5** | Consolidate alerts into a single **Urgent Tasks** feed with countdown timers. |
| **2. Discovery** | Opens the student portal on mobile to read instructions and starter files. | Mobile Dashboard → Task Brief | *"Why do I have to download 3 different PDFs just to find the rubric?"* | 😟 **2 / 5** | Display brief, rubric, and starter files on **one scrollable card** with clear hierarchy. |
| **3. Preparation** | Works on the deliverable and checks if anything is missing. | Task Checklist / Drive Link | *"I think I covered all steps, let me double-check."* | 🙂 **4 / 5** | Add an interactive **Pre-Submission Checklist** right inside the brief. |
| **4. Submission** | Uploads file or pastes public link and clicks Submit. | Upload Modal / Confirmation Screen | *"Did it actually go through? The page just refreshed."* | 😰 **1 / 5** | Show instant **upload progress + green confirmation receipt** with timestamp and ID. |
| **5. Review & Tracking** | Checks back later to see mentor feedback and score. | Status Tracker (*In Review → Approved*) | *"Nice, I can see my grade and feedback right here!"* | 😄 **5 / 5** | Send a **status update alert** the moment feedback is posted, linked to the Skill Passport. |

### Emotional Curve Summary
```text
5 |                                                  😄 (5 - Approved)
4 |                            🙂 (4 - Checklist)
3 |  😐 (3 - Alert)
2 |             😟 (2 - Scattered PDFs)
1 |                                       😰 (1 - Unclear Submit)
  +------------------------------------------------------------------>
     Awareness    Discovery    Preparation   Submission   Review
