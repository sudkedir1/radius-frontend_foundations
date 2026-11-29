# Task 1: Website Architecture & Planning

## Chosen Organisation
**Jimma Tech & Dev Summit (JTDS)**  
An annual regional technology conference and developer community gathering focused on modern web engineering, open-source software, and career growth for emerging developers.

---

## Target Visitors
* **University Students & Emerging Developers:** Computer Science and Software Engineering students looking for hands-on workshops, mentorship, and networking opportunities.
* **Local Tech Professionals & Freelancers:** Practicing frontend/backend engineers and UI/UX designers seeking to stay updated on industry trends and connect with peers.
* **Tech Recruiters & Startup Founders:** Local tech leads and startup teams looking to scout talent, showcase products, and sponsor community initiatives.

---

## Page Structure & Content Plan

### 1. `index.html` (Home)
* **Navigation Bar:** Consistent header links across all four pages (`Home`, `About`, `Schedule`, `Register`).
* **Hero Section:** Event title, tagline, event dates, location, and a primary Call-to-Action (CTA) button linking directly to `register.html`.
* **Key Highlights:** A three-column overview of core event tracks (Web Development, Cloud & Linux, UI/UX Design).
* **Featured Speakers Preview:** Brief spotlight cards for 2–3 keynote speakers with links to the full lineup.
* **Footer:** Quick navigation links, contact email, social media links, and copyright notice.

### 2. `about.html` (About)
* **Mission & Vision:** The story behind the organisation, why the summit was founded, and its goals for the local tech ecosystem.
* **Event Format & Experience:** Breakdown of what attendees can expect (keynote talks, live coding labs, panel discussions, and networking lounges).
* **Organising Team / Partners:** Profiles or logos of the core organizing committee and community sponsors.
* **Venue & Accessibility Information:** Location details, directions, and general FAQ for first-time visitors.

### 3. `schedule.html` (Schedule)
* **Schedule Overview:** Brief introduction explaining session tracks and time zones.
* **Timetable / Agenda:** A structured table or day-by-day breakdown listing session times, talk titles, speaker names, room/track labels, and difficulty levels (Beginner, Intermediate, All Levels).
* **Break & Networking Slots:** Clear indicators for registration check-in, coffee breaks, lunch, and closing remarks.

### 4. `register.html` (Register)
* **Registration Instructions:** Ticket tier overview (e.g., Free Student Pass, General Admission) and deadline notes.
* **Interactive Registration Form:**
  * **Personal Details:** Full Name (`text`), Email Address (`email`), Phone Number (`tel`).
  * **Attendee Profile:** Role/Track selection (`select` dropdown: Student, Developer, Designer, Other) and T-Shirt Size (`radio` buttons).
  * **Session Preferences:** Checkboxes (`checkbox`) to indicate interest in specific workshops.
  * **Additional Notes & Consent:** Textarea (`textarea`) for dietary/accessibility needs, terms agreement checkbox, and a `Submit` button.
  # Task 1: Website Architecture, Planning & HTML Concepts

## 1. Website Plan

### Chosen Organisation
**Jimma Tech & Dev Summit (JTDS)**  
An annual regional technology conference and developer community gathering focused on modern web engineering, open-source software, and career growth for emerging developers.

### Target Visitors
* **University Students & Emerging Developers:** Computer Science and Software Engineering students looking for hands-on workshops, mentorship, and networking opportunities.
* **Local Tech Professionals & Freelancers:** Practicing frontend/backend engineers and UI/UX designers seeking to stay updated on industry trends and connect with peers.
* **Tech Recruiters & Startup Founders:** Local tech leads and startup teams looking to scout talent, showcase products, and sponsor community initiatives.

### Page Structure & Content Plan

#### `index.html` (Home)
* **Navigation Bar:** Consistent header links across all four pages (`Home`, `About`, `Schedule`, `Register`).
* **Hero Section:** Event title, tagline, event dates, location, and an in-page anchor link to the conference tracks.
* **Core Conference Tracks:** Nested unordered list covering Web Development, Linux & Git, and Product Design.
* **How to Participate:** Ordered registration steps, external resource link, and local event photos.
* **Footer:** Physical venue address, contact email, and copyright notice.

#### `about.html` (About)
* **Mission & Vision:** The story behind the organisation, why the summit was founded, and its goals for the local tech ecosystem.
* **Event Format & Experience:** Breakdown of keynote talks, live coding labs, panel discussions, and networking lounges.
* **Organising Team & Partners:** Profiles or logos of the core organizing committee and community sponsors.
* **Venue & Accessibility Information:** Location details, directions, and general FAQ for first-time visitors.

#### `schedule.html` (Schedule)
* **Schedule Overview:** Brief introduction explaining session tracks and time zones.
* **Timetable / Agenda:** A structured table listing session times, talk titles, speaker names, room/track labels, and difficulty levels.
* **Break & Networking Slots:** Clear indicators for registration check-in, coffee breaks, lunch, and closing remarks.

#### `register.html` (Register)
* **Registration Instructions:** Ticket tier overview (Free Student Pass, General Admission) and deadline notes.
* **Interactive Registration Form:** Inputs for personal details (`text`, `email`, `tel`), attendee profile (`select`, `radio`), session preferences (`checkbox`), additional notes (`textarea`), and form submission.

---

## 2. Short Answers

### What is the difference between a tag, an element and an attribute?
* **Tag:** The syntax markers enclosed in angle brackets used to start or end a piece of markup, such as `<p>` (opening tag) and `</p>` (closing tag).
* **Element:** The complete building block consisting of the opening tag, everything inside it (text or nested elements), and the closing tag—for example, `<p>Welcome to the summit.</p>`.
* **Attribute:** Extra configuration or metadata placed inside the opening tag as a `name="value"` pair that modifies how the element behaves or describes it, such as `lang="en"` on `<html>` or `src="images/summit-hero.jpg"` on `<img>`.

### Which void elements did you use, and why do they have no closing tag?
In `index.html`, I used four void elements: `<meta>`, `<img>`, `<hr>`, and `<br>`.  
Void elements represent self-contained instructions, external resources, or structural breaks rather than containers for text or child HTML nodes. Because the HTML specification forbids them from holding any inner content, a closing tag would be meaningless and invalid.

### What does `rel="noopener"` protect against?
When a link uses `target="_blank"` to open a page in a new tab, older browsers allowed the newly opened page to access the original tab's `window.opener` object via JavaScript. A malicious external site could exploit `window.opener.location` to silently redirect your original tab to a fake phishing login page (an attack known as *tabnabbing*). Adding `rel="noopener"` severs that connection so the new tab runs in its own isolated browsing context with `window.opener` set to `null`.

### What can differ between the HTML you wrote and what the Elements panel shows?
The source `.html` file is the raw text sent to the browser, whereas the DevTools **Elements** panel displays the live **DOM (Document Object Model)** tree after the browser parses and renders the page:
* **Automatic error correction:** If you forget a closing tag, misnest elements, or omit optional wrappers (like `<tbody>` inside a `<table>`), the browser's HTML parser automatically repairs the structure in the DOM.
* **JavaScript mutations:** Any elements, classes, or attributes dynamically added, edited, or deleted by scripts after page load appear in the Elements panel even though they do not exist in the original source file.
* **Whitespace and entity normalization:** Character entities like `&` or `©` are decoded into their actual characters (`&`, `©`), and extra source-code indentation or line breaks may be collapsed.