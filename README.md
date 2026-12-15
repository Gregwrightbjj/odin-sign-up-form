# Project 06 · Odin Sign-up Form

A practice sign-up page for a fictional service, built for The Odin Project’s Intermediate HTML and CSS course. The page pairs a fern photo and Odin wordmark with an account form. The browser checks the required fields before showing a confirmation, so you can practice making a form that helps someone spot and fix mistakes. [Project assignment](https://www.theodinproject.com/lessons/node-path-intermediate-html-and-css-sign-up-form)

## Visual walkthrough

| Desktop · 1120px wide | Phone · 390px viewport |
| --- | --- |
| ![Desktop form with the fern beside the form and two columns of fields](docs/screenshots/sign-up-form-browser.png) | ![Full phone page with the fern above the form and one field per row](docs/screenshots/sign-up-form-phone-browser.png) |

**How to read it.** First find the fern and the First name and Last name fields. On desktop, the fern is beside the form and the fields share a row. On the phone, the fern becomes a banner and the fields stack. Scroll through the phone layout to reach **Create Account**. The same six fields and button work in both views.

[See the original layout sketch](docs/screenshots/sign-up-form-layout.svg) · [Open the full project walkthrough](https://github.com/Gregwrightbjj/Full_Stack/blob/main/PROJECT_CHEAT_SHEETS/odin-sign-up-form.md)

**What you just did.** You checked one form at two sizes. The browser places fields in pairs at desktop width and stacks them at phone width. The stack gives each field room while keeping the same information and button within reach.

## GitHub Pages

[Open the sign-up form](https://gregwrightbjj.github.io/odin-sign-up-form/)

This is the project’s GitHub Pages address. If you see GitHub’s 404 page, check **Settings → Pages** for the repository’s publishing settings and deployment status.

## What the project demonstrates

Follow the **Email** field. Clicking its label focuses the input because the label’s `for` matches the input’s `id`. The browser uses `type="email"` to decide what a valid entry looks like. Try `maya`, then `maya@example.com`. The second value passes the field’s format check. The demo displays confirmation only after all required fields pass their checks.


- **Layout.** Flexbox places the photo panel beside the form. CSS Grid aligns the six fields in two columns on desktop. At `44rem` wide or less, a media query puts the photo above the form and changes the field grid to one column. The logo sits on a translucent strip, and the photo credit is positioned at the bottom of the image panel.
- **Accessible form structure.** Every field has a visible label connected to it through matching `for` and `id` values. The email, telephone, and password types give the browser context for keyboard, autocomplete, and input behavior.
- **Browser validation.** The name, email, and password fields are required. Phone is optional. Each password field has an eight-character minimum. The focused field has a blue border and subtle shadow, and `:user-invalid` gives an invalid password field a red border after interaction.
- **Demo submission.** Once the browser checks pass, a small script keeps the user on the page and shows a confirmation message. The demo has no account service or data storage. The password fields are checked individually.

**What Odin expects the browser to check.** Try `maya` in Email. The browser checks that field’s format because it says `type="email"` in the HTML. A password can pass the length rule by itself. Whether the two passwords match is a different question that needs JavaScript, which Odin teaches later. The goal for this assignment is individual field checks and the desktop design. The phone layout in this saved build is extra practice.

## Run it locally

Open `index.html` in a browser. From the repository folder in WSL, you can open it in your Windows browser with:

```bash
# Open the form in Windows. Expect the fern panel and six form fields.
# Click the Email label and check that the cursor moves into its input.
explorer.exe "$(wslpath -w "$PWD/index.html")"
```

**What these commands do.** WSL translates the HTML file’s path. Windows opens the file in the associated browser.

| Try this | Expected result |
| --- | --- |
| Click the **Email** label, then press **Tab**. | The label focuses its input and the blue focus style follows you through the form. |
| Try to submit with required fields empty or use `maya` as the email. | The browser identifies a field that needs fixing. |
| Try a password shorter than eight characters, then correct it. | The invalid password border appears after interaction and clears when the field passes its check. |
| Use test values that satisfy all requirements. | The page displays a browser-check confirmation. |

**Try one complete submission.** Enter `Maya` as the first name, `Chen` as the last name, and `maya@example.com` as the email. Leave Phone blank. Enter `Practice123` in both password boxes and click **Create Account**. Look below **Create Account** for **All fields passed the browser checks.** This confirms the optional field can stay empty while the required fields pass. Use sample values for this demo.

**Follow one example.** Click the **Email** label. HTML connects it to the input because `for="email"` matches `id="email"`. Now enter `maya` and try to submit. The label already did its job by focusing the field. The format check is a separate job done by the browser because the input has `type="email"`.

## If you get stuck

| What you see | What it means | What to check first |
| --- | --- | --- |
| Clicking **Email** leaves the cursor where it was. | The label may not be connected to the email input. | In the HTML, compare the label's `for="email"` with the input's `id="email"`. |
| The fields are still squeezed into pairs at 390 pixels. | The layout may still be using its desktop column rules. | Set Chrome's device width to **390px**, then inspect the field grid and check which media query is active. |

**How to read it.** Watch the label you click and the field the browser points to. Those two checks tell you whether the label and validation rules help a person use the form.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure, form controls, and the demo submit handler. |
| `style.css` | Layout, typography, and focus and validation styles. |
| `images/background.jpg` | The photo used in the sidebar. |
| `images/odin-lined.png` | The Odin logo used on the photo overlay. |

## Credits

- Fern photograph by [Halie West on Unsplash](https://unsplash.com/photos/green-leaf-plant-in-close-up-photography-25xggax4bSA).
- Odin logo and reference design from [The Odin Project](https://www.theodinproject.com/lessons/node-path-intermediate-html-and-css-sign-up-form).
- [Cinzel](https://fonts.google.com/specimen/Cinzel) from Google Fonts, with Georgia and a generic serif as fallbacks.

## What you just did

You built a form whose labels help people find the right fields and whose HTML rules help the browser catch bad entries. Clicking **Email** moves the cursor into that field. Trying to submit a short password shows the browser’s check, and resizing to phone width shows the same form stacking to fit.
