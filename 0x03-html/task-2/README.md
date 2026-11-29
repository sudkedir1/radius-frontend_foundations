# Task 2: Semantic Structure & Multi-Page Architecture

## 1. Heading Outline Across All Four Pages

### `website/index.html`
* `<h1>` Jimma Tech & Dev Summit 2026
  * `<h2>` Core Conference Tracks
  * `<h2>` How to Participate

### `website/about.html`
* `<h1>` About Jimma Tech & Dev Summit
  * `<h2>` Our Mission and Story
  * `<h2>` Community Impact & Highlights
    * `<h3>` How Local Student Clubs Shipped 14 Open-Source Tools
    * `<h3>` Expanding Mentorship Through the Peer Cohort Fellowship
  * `<h2>` Venue & Accessibility
  * `<h2>` Quick Facts for Visitors

### `website/schedule.html`
* `<h1>` Summit Schedule & Timetable
  * `<h2>` Day 1: Web Foundations & Linux Tooling (December 18)
  * `<h2>` Day 2: Architecture, UI Systems & Demos (December 19)

### `website/register.html`
* `<h1>` Register for JTDS 2026
  * `<h2>` Ticket Tiers & Deadlines
  * `<h2>` Attendee Registration Form

---

## 2. Justification of Structural & Semantic Elements

### `index.html`
* `<section id="hero">`: Groups the primary introductory banner, value proposition, and hero image as the opening thematic block of the home page.
* `<section id="tracks">`: Groups the conference curriculum overview, nested track list, and lab photograph under a single `<h2>` heading.
* `<section id="participate">`: Groups the step-by-step registration instructions and external documentation link into a distinct thematic section.

### `about.html`
* `<section id="mission">`: Groups the organization's origin story, core purpose, and speaker policy under its own `<h2>` heading.
* `<section id="community-impact">`: Acts as a thematic container grouping multiple standalone community highlight articles under one shared `<h2>` heading.
* `<article id="story-open-source">`: Represents a self-contained story about the 2025 student hackathon that makes complete sense independently if syndicated or shared on its own.
* `<article id="story-women-in-tech">`: Represents an independent story about the Peer Cohort Fellowship that stands alone as a complete narrative unit.
* `<section id="venue">`: Groups the physical location and accessibility details under a dedicated `<h2>` heading.
* `<aside aria-label="Quick Event Facts">`: Holds supplementary reference facts (dates, opening hours, packing list, and pricing) that support the main page content without interrupting the core narrative.

### `schedule.html`
* `<section id="day-one">`: Groups all Day 1 agenda details and timetable rows under the Day 1 `<h2>` heading.
* `<section id="day-two">`: Groups all Day 2 agenda details and timetable rows under the Day 2 `<h2>` heading.

### `register.html`
* `<section id="ticket-tiers">`: Groups ticket pricing and eligibility rules together before the user fills out the form.
* `<section id="registration-form">`: Groups the complete attendee registration form and its fieldsets under a dedicated `<h2>` heading.

### `<div>` Usage
* **Zero `<div>` elements were used** across any of the four pages because every structural and thematic grouping corresponded directly to a standard HTML5 semantic landmark (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, or `<footer>`).

---

## 3. Semantic Formatting Differences

### `<strong>` vs. `<b>`
* **`<strong>` (Semantic Importance):** Indicates that the enclosed text carries strong importance, seriousness, or urgency (for example, highlighting mandatory policies or critical statistics). Screen readers may change vocal emphasis to convey that importance.
* **`<b>` (Stylistic Offset):** Draws visual attention to keywords or product names without adding extra semantic importance or urgency, functioning purely as a typographical convention.

### `<em>` vs. `<i>`
* **`<em>` (Stress Emphasis):** Marks words that carry verbal stress emphasis that changes or sharpens the nuance of a sentence when read aloud (e.g., *"direct"* access vs. indirect access).
* **`<i>` (Alternate Voice or Mood):** Offsets text in a different voice or register—such as technical terms, foreign phrases, ship names, or thoughts—without implying verbal stress emphasis.

---

## 4. How `<title>` and `<meta name="description">` Appear in Search Results
* **`<title>`:** Appears as the large, clickable blue headline link for each result on a search engine results page (SERP), as well as the label shown in browser tabs and bookmarks.
* **`<meta name="description">`:** Provides the short summary snippet displayed directly underneath the clickable title link in search results, helping users decide whether the page matches their search intent before clicking.