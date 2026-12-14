# Registration Form Validation

A client-side registration form built with HTML, CSS, and JavaScript. It checks the form fields in the browser and displays a success page when the entered values pass validation.

## Validation rules

- Full name must contain at least 5 characters.
- Email must include an `@` character.
- Phone number must contain 10 numeric characters.
- Password must be at least 8 characters and cannot be `password` or match the name (case-insensitively).
- Confirmation password must match the password.

Validation errors appear beside their corresponding fields. A valid form displays a confirmation and navigates to `success.html`; the form does not send data to a server.

## Run locally

Clone or download this repository, then open `index.html` in a modern web browser. No build step is required. Bootstrap and Bootstrap Icons are loaded from CDNs, so an internet connection is needed for those assets.

## Project files

- `index.html` — registration form
- `script.js` — client-side validation and success navigation
- `style.css` — form styling
- `success.html` — registration success page
