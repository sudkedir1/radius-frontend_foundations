# Task 3: Tables, Media & Content Elements

## 1. Why the Table Is Real Data and What `scope` Tells a Screen Reader
* **Real Tabular Data:** The session timetable represents genuine two-dimensional structured data where every row corresponds to a specific scheduled time slot and every column provides a distinct attribute for that session (`Time Slot`, `Day`, `Session Title`, `Track & Room`, and `Skill Level`). None of the table markup is used to position layout columns or navigation bars.
* **Role of `scope`:** Setting `scope="col"` on column headers and `scope="row"` on row headers explicitly associates each data cell (`<td>`) with its corresponding row and column labels. When a screen reader user navigates cell by cell across a row or down a column, the screen reader announces the relevant time slot and column header automatically so the user never loses context.

---

## 2. Why `<figure>` and `<figcaption>` Are Better Than a `<div>` with an `<img>` and `<p>`
* **Explicit Semantic Binding:** A `<div>` with a `<p>` creates only visual proximity; browsers, search engines, and screen readers have no programmatic guarantee that the paragraph describes that specific image.
* **Self-Contained Unit:** Wrapping an `<img>` inside `<figure>` with a `<figcaption>` creates a single semantic unit whose caption is directly linked to the media item, allowing assistive technologies to announce the image together with its caption and enabling search engines to index the relationship accurately.

---

## 3. What a Visitor Sees When the Browser Cannot Play the Video
If a visitor uses an older browser that lacks HTML5 `<video>` support or cannot decode the `video/mp4` format, the browser ignores the `<source>` element and renders the fallback content placed inside the `<video>` tags:
> *"Your browser does not support embedded HTML5 video. You can download the summit preview video (MP4) to watch it locally."*

This gives the visitor a clear explanation and a direct downloadable link (`<a href="media/summit-preview.mp4" download>`) so they can still access the recording offline.

---

## 4. Source and Credit of Every Media File
* **`website/images/summit-hero.jpg`:** Original event photograph captured for the Jimma Tech & Dev Summit documentation (self-authored / project asset).
* **`website/images/workshop-lab.jpg`:** Original computer lab session photograph captured for the Jimma Tech & Dev Summit documentation (self-authored / project asset).
* **`website/media/summit-preview.mp4`:** Short self-recorded local screen/camera walkthrough (`< 5 MB`, MP4 H.264) created specifically for the Jimma Tech & Dev Summit schedule preview.
* **`website/media/welcome-briefing.mp3`:** Short self-recorded voice welcome message (`< 5 MB`, MP3) recorded locally on Ubuntu for the Jimma Tech & Dev Summit schedule page.

---

## 5. Why an `<iframe>` Source Must Be Trusted
An `<iframe>` embeds an external web page directly inside your own document's viewport. If the embedded source is untrusted or compromised, it can:
* **Phish Visitors:** Display fake login prompts or deceptive overlays disguised as part of your website (clickjacking).
* **Run Malicious Scripts or Trackers:** Execute unwanted third-party tracking scripts, crypto-miners, or drive-by downloads within your page's visual context.
* **Degrade Security Posture:** Embedding content over insecure HTTP or from unverified domains exposes visitors to man-in-the-middle tampering. Using a reputable provider over HTTPS (such as OpenStreetMap) ensures safe, predictable rendering.