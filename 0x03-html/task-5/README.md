# Task 5: Accessibility, Validation & Debugging Challenge

## 1. Problems Found and Repaired in `broken.html` (15 Issues)

1. **Missing `<!DOCTYPE html>` declaration:**
   - **Why it matters:** Without the HTML5 doctype, browsers can fall back into Quirks Mode, causing inconsistent layout and parsing behavior.
   - **How I fixed it:** Added `<!DOCTYPE html>` as the very first line of `fixed.html`.

2. **Missing `lang` attribute on `<html>`:**
   - **Why it matters:** Screen readers rely on `lang="en"` to select the correct pronunciation engine and voice profile.
   - **How I fixed it:** Updated `<html>` to `<html lang="en">`.

3. **Missing `<meta charset="UTF-8">`, `<meta name="viewport">`, and `<title>` inside `<head>`:**
   - **Why it matters:** Omitting `<title>` is a W3C validator error and leaves browser tabs and screen reader page announcements blank; missing `charset` and `viewport` break character encoding and mobile scaling.
   - **How I fixed it:** Added `<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, and `<title>Upcoming Workshop | Radius Events</title>`.

4. **Non-semantic `<div class="header">` instead of `<header>` and missing `<main>` landmark:**
   - **Why it matters:** Assistive technologies use `<header>` and `<main>` landmarks to let keyboard and screen-reader users jump directly to primary content.
   - **How I fixed it:** Replaced `<div class="header">` with `<header>` and wrapped the primary workshop content inside `<main>`.

5. **Multiple `<h1>` headings on the same page (`Radius Events` and `Upcoming Workshop`):**
   - **Why it matters:** Each page should have a single primary `<h1>` representing the main topic of that specific document; using `<h1>` for a recurring site brand banner weakens document hierarchy.
   - **How I fixed it:** Changed the site brand name inside `<header>` to `<p>Radius Events</p>` and kept `<h1>Upcoming Workshop</h1>` as the single page-level heading.

6. **Skipped heading level (`<h1>` jumping directly to `<h4>Details</h4>`):**
   - **Why it matters:** Skipping `<h2>` and `<h3>` breaks the logical document outline for screen-reader users navigating by headings.
   - **How I fixed it:** Changed `<h4>Details</h4>` to `<h2>Details</h2>`.

7. **Missing `alt` attribute on `<img src="hall.jpg">`:**
   - **Why it matters:** An `<img>` without an `alt` attribute fails W3C validation and forces screen readers to read out the raw filename instead of describing the image.
   - **How I fixed it:** Pointed `src` to a valid local image (`../website/images/summit-hero.jpg`) and added a descriptive `alt` attribute.

8. **Improperly nested formatting tags (`<b>Important: <i>seats are limited.</b></i>`):**
   - **Why it matters:** Overlapping closing tags violate HTML tree nesting rules (producing a W3C parse error) and produce unpredictable DOM trees across browsers.
   - **How I fixed it:** Fixed the nesting order (`inner` closes before `outer`) and switched to semantic `<strong>` and `<em>`: `<p><strong>Important: <em>seats are limited.</em></strong></p>`.

9. **Unclosed `<li>` tags inside `<ul>`:**
   - **Why it matters:** While browsers attempt error recovery, explicitly closing `</li>` keeps the DOM structure unambiguous and easier to maintain.
   - **How I fixed it:** Added explicit `</li>` closing tags to both list items.

10. **Missing table structure (`<caption>`, `<thead>`, `<tbody>`, `<th scope="col">`):**
    - **Why it matters:** Using plain `<td>` cells for column headers (`Day` and `Time`) prevents screen readers from announcing column headers when users navigate data cells.
    - **How I fixed it:** Added `<caption>`, `<thead>`, and `<tbody>`, and converted `Day` and `Time` into `<th scope="col">`.

11. **Non-descriptive link text (`Click here`):**
    - **Why it matters:** Screen-reader users frequently browse lists of links out of surrounding paragraph context; `"Click here"` gives zero indication of the destination.
    - **How I fixed it:** Rewrote the link text to describe its destination: `MDN Web Docs`.

12. **Unsafe external link (`target="_blank"` without `rel="noopener noreferrer"`):**
    - **Why it matters:** Opening a new tab without `rel="noopener"` exposes `window.opener` to potential tabnabbing attacks.
    - **How I fixed it:** Added `rel="noopener noreferrer"` to the external `<a>` element.

13. **Unassociated form label (`<span>Email</span> <input type="text">`):**
    - **Why it matters:** A `<span>` is not programmatically connected to the `<input>`, so screen readers announce an unlabeled text box and clicking the word `"Email"` does not focus the input.
    - **How I fixed it:** Replaced `<span>` with `<label for="attendee-email">Email</label>` and added matching `id="attendee-email"` and `name="email"` attributes on the input.

14. **Wrong input type (`type="text"` instead of `type="email"`):**
    - **Why it matters:** `type="text"` provides no native email format validation and does not trigger the `@` email keyboard on mobile devices.
    - **How I fixed it:** Changed `type="text"` to `type="email"` and added `required`.

15. **Fake clickable button (`<div onclick="send()">Send</div>`):**
    - **Why it matters:** A `<div>` is not focusable with `Tab`, does not respond to `Enter` or `Space`, and is not exposed as a button in the browser accessibility tree.
    - **How I fixed it:** Replaced the `<div>` with a native `<button type="submit">Send</button>` inside a semantic `<form>`.

---

## 2. Keyboard Test Notes & Changes Made

* **Navigation & Skip Link:** Pressing `Tab` on initial page load immediately focuses the `Skip to main content` link at the top of every page; pressing `Enter` moves focus directly to `<main id="main-content">`, bypassing the navigation list.
* **Links & Controls:** Pressing `Tab` and `Shift+Tab` moves sequentially through every navigation link, in-page anchor, external link, video/audio player control, and the footer back-to-top link (`↑`). All links activate with `Enter`.
* **Registration Form (`register.html`):**
  * Text, email, tel, username, password, date, number, and textarea inputs accept keyboard input and navigate cleanly with `Tab` / `Shift+Tab`.
  * The `<select>` dropdown opens with `Space`/`Enter` and cycles options with the `Up`/`Down` arrow keys.
  * The radio button group switches tiers using the `Up`/`Down` and `Left`/`Right` arrow keys, and checkboxes toggle with `Space`.
  * Both `Submit Registration` and `Reset Form` buttons focus via `Tab` and trigger via `Enter` or `Space`.
* **Changes Made During Audit:** Removed redundant `aria-label="Main Navigation"` from `<nav>` (since each page has only one `<nav>`) and added `id="top"` on `<body>` so the footer icon-only link (`aria-label="Back to top of page"`) reliably returns keyboard focus to the top of the document.

---

## 3. Automated Tools vs. Human Judgment

* **One issue an automated tool found:** The W3C HTML Validator immediately flagged the overlapping `<b>` and `<i>` tags (`Stray end tag b`) and the missing `alt` attribute on `<img>` in `broken.html`.
* **One thing no automated tool could judge:** Whether the `alt` text on `summit-hero.jpg` accurately describes what is actually happening in the photograph, or whether `"Click here"` makes sense in context—automated tools can verify that an `alt` attribute exists, but only a human can judge whether the description is truthful and meaningful.

---

## 4. "No ARIA is Better Than Bad ARIA" & `aria-expanded`

* **"No ARIA is better than Bad ARIA":** Native HTML elements (`<nav>`, `<main>`, `<button>`, `<label>`, `<input>`) already come with built-in keyboard behavior and accurate accessibility roles. Adding incorrect, redundant, or incomplete ARIA attributes can override native semantics, announce false states, or trap assistive technology users—creating worse barriers than leaving plain semantic HTML alone.
* **Why `aria-expanded` should not be added to a button that cannot yet open anything:** `aria-expanded="false"` promises screen-reader users that activating the button will reveal a collapsible panel, menu, or disclosure region. Putting `aria-expanded` on a static button that has no JavaScript toggle or expandable target misleads users into thinking content appeared or failed to open when they press it.