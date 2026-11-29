# Task 4: Web Forms & Native HTML5 Validation

## 1. Native Validation Test Results

All tests below were executed directly in the browser on `website/register.html` without any JavaScript.

| Field | Input Used | Expected Result | Actual Result |
| :--- | :--- | :--- | :--- |
| Full Name (`#full-name`) | `""` (empty string) | Browser blocks submission and prompts to fill out the required field. | Submission blocked; tooltip displayed: *"Please fill out this field."* |
| Full Name (`#full-name`) | `"Ab"` (2 characters, below `minlength="3"`) | Browser blocks submission because length is less than 3 characters. | Submission blocked; tooltip displayed: *"Please lengthen this text to 3 characters or more (you are currently using 2 characters)."* |
| Email (`#email`) | `"dawit.example.com"` (missing `@`) | Browser blocks submission due to invalid email syntax. | Submission blocked; tooltip displayed: *"Please include an '@' in the email address. 'dawit.example.com' is missing an '@'."* |
| Username (`#username`) | `"dev_99!"` (contains `_` and `!`, violating `pattern="[A-Za-z0-9]{4,16}"`) | Browser blocks submission and shows the custom `title` hint. | Submission blocked; tooltip displayed: *"Please match the requested format: Username must be 4 to 16 characters long and contain only English letters and numbers (no spaces or symbols)."* |
| Password (`#password`) | `"pass12"` (6 characters, below `minlength="8"`) | Browser blocks submission due to minimum length constraint. | Submission blocked; tooltip displayed: *"Please lengthen this text to 8 characters or more (you are currently using 6 characters)."* |
| Arrival Date (`#arrival-date`) | `"2026-12-25"` (after `max="2026-12-19"`) | Browser blocks submission because the date exceeds the allowed maximum. | Submission blocked; tooltip displayed: *"Value must be 12/19/2026 or earlier."* |
| Years of Experience (`#coding-years`) | `"45"` (exceeds `max="30"`) | Browser blocks submission because the number is outside the 0–30 range. | Submission blocked; tooltip displayed: *"Value must be less than or equal to 30."* |
| Code of Conduct (`#agree-conduct`) | Unchecked required checkbox | Browser blocks submission until the mandatory agreement checkbox is ticked. | Submission blocked; tooltip displayed: *"Please check this box if you want to proceed."* |
| All Fields Valid | Valid made-up data across all required inputs (`Full Name: "Selam Tesfaye"`, `Email: "selam@example.org"`, `Username: "selam2026"`, `Password: "secret1234"`, `Date: "2026-12-18"`, `Years: "2"`, `Track: "Modern Web Engineering"`, Agreement checked) | Browser allows submission to `POST /submit` (showing expected 404/file-not-found error locally since no backend server exists). | Form passed native validation and attempted `POST` to `/submit`. |

---

## 2. Difference Between `GET` and `POST` (With Observed Query String)

* **`GET` Method:** Appends form inputs directly onto the end of the destination URL as URL-encoded `key=value` pairs after a `?` separator. `GET` requests are visible in the browser address bar, can be bookmarked or shared, and are intended for safe, read-only operations like search queries.
  * **Observed Query String:** When typing `linux` into the session search form and clicking **Search**, the browser navigated to:
```text
register.html?q=linux