# Registration Form Validation

A client-side registration form built with HTML, CSS, and JavaScript. It checks user-entered values, shows field-level error messages, and opens a confirmation page when all checks pass.

![Registration validation flow](docs/overview.svg)

## What it checks

- **Name:** at least 5 characters after trimming whitespace.
- **Email:** must contain `@` (this is a basic check, not full email verification).
- **Phone:** must be 10 characters and pass JavaScript's numeric check.
- **Password:** at least 8 characters; it cannot be `password` or match the name, ignoring case.
- **Confirm password:** must exactly match the password.

If a check fails, its message appears under the related field. If all checks pass, the app shows a confirmation and navigates to `success.html`.

## Run locally

Clone or download the repository and open `index.html` in a modern browser:

```bash
git clone https://github.com/palakbaisla/Form-Validation.git
cd Form-Validation
```

Open `index.html` from your file manager. No build step or package installation is required. Bootstrap and Bootstrap Icons are loaded from CDNs, so an internet connection is needed for those assets.

## Important privacy note

This is a front-end demonstration only. The form does not send or save registration details. Do not enter real passwords or sensitive personal information.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Registration form and field-level error areas |
| `script.js` | Validation rules and success-page navigation |
| `style.css` | Form and error-message styling |
| `success.html` | Confirmation page with a link back to the form |
| `docs/overview.svg` | Illustration of the validation flow |
