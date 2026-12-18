# Santhosh Kumar N — Developer Profile

A responsive personal profile card for Santhosh Kumar N, a software engineer based in Bengaluru, India. The page presents technical skills and professional links, and lets visitors save a contact card.

[View the live profile](https://avefold-developer-profile.vercel.app/)

## Features

- Responsive layout for desktop, tablet, and mobile screens.
- Light and dark themes, with a saved preference and system-theme fallback.
- Portfolio, GitHub, and LinkedIn links.
- Browser-generated vCard with the name, role, email, and portfolio URL.
- Keyboard focus indicators, status feedback, and reduced-motion support.

## Technology

The site uses semantic HTML, CSS, and vanilla JavaScript in a single `index.html` file. It has no runtime dependencies, build step, or external assets.

## Screenshots

| Viewport | Light | Dark |
| --- | --- | --- |
| Desktop | [Light](screenshots/Desktop-Light.jpg) | [Dark](screenshots/Desktop-Dark.jpg) |
| Tablet | [Light](screenshots/Tablet-Light.jpg) | [Dark](screenshots/Tablet-Dark.jpg) |
| Mobile | [Light](screenshots/Mobile-Light.jpg) | [Dark](screenshots/Mobile-Dark.jpg) |

## Run locally

Open `index.html` directly in a modern browser. No installation or local server is needed. An internet connection is required to visit the external profile links.

## Implementation decisions

CSS custom properties define both color themes. A saved preference takes priority over the system preference when browser storage is available. The contact card is generated locally as a vCard 3.0 file, and a short lockout prevents accidental duplicate downloads. Responsive CSS adapts the card and actions to narrow screens without changing the content.

## Testing

- Chrome responsive previews were inspected at widths of 320, 375, 430, 768, and 1440 pixels in both themes. The final screenshots were regenerated at 1440 × 900, 768 × 1024, and 390 × 844 in both themes.
- Playwright checks at those screenshot sizes found no horizontal overflow or page console errors. Keyboard tab order and focus outlines, theme persistence, contact download and vCard fields, animations, and reduced-motion behavior passed.
- Selected text and button color combinations exceeded a 4.5:1 contrast ratio in both themes. Simulated checks covered storage failure, duplicate download protection, retry, and error feedback.
- On the production site, Chrome checks confirmed that the layout fit at 375 px and 1280 px, the theme persisted after reloading, and the contact download started. The portfolio, GitHub and LinkedIn links opened the intended profiles in the test browser.

## Known limitations

- Physical devices, other browsers, and screen readers have not been comprehensively tested.
- If browser storage is unavailable, theme changes work for the current page but cannot persist. Download feedback confirms initiation, not import into a contact app.
