# Ritendra Kumar — Profile Card

A compact AveFold practical assignment built with OpenAI Codex. The entire webpage lives in `index.html`, with embedded CSS and JavaScript, no dependencies, and no external font or image requests.

## Execution plan and implementation

1. **Content and structure:** semantic header, main, profile article, skills list, and footer. Use editable placeholder profile details and exactly three technical skills.
2. **Consistent design:** CSS custom properties for colors, shared spacing and control styles, a sage/lime palette, and a CSS initials illustration.
3. **Responsive layout:** two-column desktop card, single-column mobile card below 760px, wrapping skills and actions, and at least 44px-tall controls.
4. **Interactions:** system-aware light/dark mode, saved preference applied before the first paint, and copy-email feedback with a manual fallback.
5. **Quality checks:** browser checks for layout, keyboard access, theme persistence, and copying; dependency-free behavior checks for error paths.

## Open the page

Double-click `index.html` to open it in a modern browser. No installation or build is required.

For a localhost preview with Node.js installed:

```sh
node preview.cjs
```

Open http://127.0.0.1:4173. Stop the server with Ctrl+C. This optional server exposes only the profile page and listens only on the local machine.

Clipboard permissions vary by browser, especially for files opened directly. If copying is blocked, the page displays the email so it can be selected and copied manually. The “Let’s talk” link uses the device’s configured email application; it does not send an email automatically.

## Personalize

- Edit the name, role, bio, skills, availability, and interests in `index.html` to reflect your own information.
- Replace `ritendra@example.com` in the contact link. The copy button reads that same address, avoiding duplicate configuration.
- Edit the initials in the brand mark and illustration, plus the document title and description.
- Adjust the CSS variables at the top of the stylesheet to change the palette.

## Validation

Run the behavior checks with Node.js:

```sh
node --test test.cjs
```

These check saved/system theme precedence, invalid saved values, blocked storage, the exact address passed to the clipboard API, and denied clipboard access. They use simulated browser APIs; they supplement the browser checks.

Browser checks completed on the localhost preview:

- Desktop light layout and mobile dark layout visually inspected.
- 375px and 320px viewport widths: no horizontal document overflow.
- Theme toggle works and the chosen theme survives reload.
- Keyboard Enter activates the theme and copy controls; Tab moves through the contact actions.
- Copy action displays success feedback; the browser clipboard inspection API did not independently expose the copied content.
- No browser console errors or warnings during the checks.

Direct-file behavior and the external email application were not exercised by the automated browser. Before submission, open `index.html` on your device, confirm the contact details, and try these flows once yourself.

## Submission preparation

Suggested description (adjust after your own checks):

> I built a responsive personal profile card in a single HTML file with three technical skills, persistent light/dark mode, and a copy-email feature with accessible feedback. I tested desktop and mobile layouts, keyboard controls, theme persistence, and storage/clipboard failure handling.

Capture the actual Codex interface showing your prompt and completed work, with the device date/time visible, as requested by AveFold. Exclude unrelated private information. Submit that screenshot and your own Codex account email in the assignment form; no submission has been made by this project.
