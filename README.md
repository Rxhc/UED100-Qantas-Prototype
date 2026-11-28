# UED100 Assessment 3 — Qantas-inspired flight booking UX prototype

 Uploading this to GitHub, so just noting that this is not the official Qantas website, is not affiliated with Qantas, and is not connected to flight or payment services. All fare names, amounts, flight times, and booking states are illustrative. Original SVG artwork is supplied locally.

## How to run in Visual Studio Code

1. Extract the ZIP and open the `Qantas_UED100_Prototype` folder in VS Code.
2. Install the **Live Server** VS Code extension (optional but recommended).
3. Right-click `index.html` → **Open with Live Server**, or open `index.html` directly in your browser.
4. Internet access is needed only for the Bootstrap CDN stylesheet; the custom styles and JavaScript are local.
5. Open `wireframes/wireframes.html` to view planning layouts.

## Features

- Choose Return or One-way and set route, dates, passenger count, and cash or points mode.
- Select **Search flights**. Invalid inputs show contextual messages; valid inputs display **sample** fare options.
- Select a fare, enter **fictional** traveller details, review your trip, and complete the demonstration (no purchase).
- Use the mobile-width browser inspector to test the responsive navigation.
- Try invalid email, missing contact fields, and messages shorter than 10 characters.
- The session warning appears after three minutes, followed by a 60-second simulated expiry window.
- Keyboard-only path using Tab, Shift+Tab, Enter, and Space

## Source file structure

```
Qantas_UED100_Prototype/
  index.html                 HTML and all page sections
  css/styles.css             Responsive styles and focus/contrast rules
  js/app.js                  Validation, mobile nav, fare UI, progress, session demo
  assets/hero-flight.svg     Original lightweight aviation illustration
  wireframes/wireframes.html Annotated low-fidelity desktop/mobile planning wireframes
  docs/ Assessment 1 Alignment.md  Assessment 1 Alignment
  README.md                  Setup and usage
```



## Limitations

The UI is not a production-ready airline booking service. Client-side validation can be bypassed, and real deployments would require validated server APIs, secure HTTP-only cookies, CSRF protection, HTTPS, rate limiting, secure payment integrations, appropriate CSP and error handling. The simulated session timer is not authentication security. No user input or PII is intentionally saved or transmitted by the custom app JavaScript.



## Interactive Figma mockup

(https://www.figma.com/design/DKzlLN9UVIOio3WbTKYgqR) — This is my editable wireframe with linked desktop and mobile booking journeys (7 screens, 11 navigation connections). Use Figma's Present mode to try the interactions. This is separate from the working HTML/CSS/JavaScript website.

## Assessment 3 validation and demonstration data

Baseline: commit 773576b47182edefbe75d0728ecb666043e9091c on main. Assessment 3 changes are on assessment-3.

- Manage booking, check-in and flight credit: DEMO12 / Smith.
- Flight status: QF123.
- Member demo requires no credentials.
- Destination illustrations are original AI-assisted SVG assets.
- Accessibility and responsive changes respond to baseline Lighthouse audits and screenshots. Repeat mobile and desktop Lighthouse, keyboard checks, responsive checks and form tests before claiming improvements.
- Three-profile cognitive walkthrough is an analytical review, not human participant testing. Human testing remains outstanding unless the facilitator approves an alternative.
- Generative AI assisted source review, implementation, documentation and interpretation of supplied evidence. The student must review and test the final work.

## Final refinement and retest
The latest refinement uses the visible brand text as the link name and stacks airport fields at widths of 620px or below. Earlier revised Lighthouse scores (desktop 100/100/100/100; mobile 99/100/100/100) predate these final changes. Run fresh audits and verify the full booking, shortcuts, tablet layout and session expiry before submission. No human participant sessions have been conducted or represented as completed.
