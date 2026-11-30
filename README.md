# Testimonials Grid Section

A responsive page presenting the experiences of five coding bootcamp graduates.
Built with semantic HTML and Tailwind CSS, it displays complete testimonials
in one column on mobile, two on tablets, and four on desktop.

This project is a solution to the
[Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7).

**Quick links:** [Live demo](https://pettik-testimonials-grid-section.netlify.app/) · [Desktop screenshot](images/solution-desktop.png) · [Mobile screenshot](images/solution-mobile.png)

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Solution screenshots](#solution-screenshots)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Implementation](#implementation)
  - [Local development](#local-development)
  - [Testing and verification](#testing-and-verification)
- [Reflection](#reflection)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Links](#links)
- [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

The project presents five graduate testimonials in a responsive card grid.
Each card includes a portrait, the graduate's name, a summary, and a full review.
The layout adapts across mobile, tablet, and desktop screens while preserving
the testimonials' reading order.

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size.
- Read all five testimonials without horizontal scrolling.
- Experience a consistent, accessible, and responsive interface.

The solution implements a mobile-first approach, transitioning from
a single-column mobile layout to a two-column tablet layout and
a four-column desktop grid.

### Solution screenshots

These screenshots show the built Tailwind CSS page from this repository.
They were captured in Chrome after the web font and all five portraits
finished loading. The page implementation has not changed since capture.

#### Desktop

![Finished Tailwind solution on desktop, with five testimonials arranged in a four-column grid](images/solution-desktop.png)

_Viewport and full-page screenshot: 1440 × 1029 px._

#### Mobile

<img src="images/solution-mobile.png"
     alt="Finished Tailwind solution on mobile, showing all five complete testimonials in a single column"
     width="375" />

_Viewport: 375 × 812 px. Full-page screenshot: 375 × 1955 px._

Screenshots captured on 30 November 2026. Use the image links above to inspect
the full-size desktop and mobile captures.

## My process

### Built with

- Semantic HTML: `main`, `article`, `header`, `blockquote`, and descriptive headings.
- Tailwind CSS 3.4: utilities and shared card styles in `@layer components`.
- CSS Grid: flexible tracks and column/row spans for the testimonial arrangement.
- Flexbox: alignment of each portrait with the graduate's name and status.
- Mobile-first breakpoints in `rem`, relative font sizes, and content-sized cards.
- Tailwind CLI and Autoprefixer: generation of the committed stylesheet.
- Barlow Semi Condensed: the project's typeface, loaded through Google Fonts.

### Implementation

The layout uses CSS Grid for the testimonial cards and Flexbox
for the author information inside each card.

The responsive grid consists of three layout configurations:

| Screen size | Breakpoint  | Layout    |
| ----------- | ----------- | --------- |
| Mobile      | Below 768px | 1 column  |
| Tablet      | From 768px  | 2 columns |
| Desktop     | From 1024px | 4 columns |

On desktop, selected cards span multiple columns or rows
to recreate the original design.

Shared component styles are defined using Tailwind's
`@layer components`, while colors, typography, shadows,
and other design tokens are centralized in `tailwind.config.js`.

The implementation also focuses on accessibility through:

- Semantic HTML elements.
- Logical heading hierarchy.
- Consistent reading order.
- Accessible image handling.
- Flexible card heights without content clipping.

### Local development

Node.js and npm are required to build the project locally.

Install dependencies:

```sh
npm ci
```

Build the Tailwind CSS stylesheet:

```sh
npm run build
```

Watch for changes during development:

```sh
npm run watch
```

Open `index.html` in your browser.

The project does not require a backend or runtime JavaScript.

### Testing and verification

The implementation was tested using headless Chrome at
the following viewport widths:

- 320px
- 375px
- 768px
- 800px
- 1024px
- 1440px

The verification included:

- Responsive layout behavior.
- Horizontal overflow detection.
- Visibility of all five testimonials.
- Font and image loading.
- Increased root font size from 16px to 32px
  at selected viewport widths.
- Successful Tailwind CSS compilation.

Manual screen-reader testing, browser zoom testing,
and detailed comparison with the challenge design remain future improvements.

## Reflection

### What I learned

The main responsive challenge was keeping the full testimonials readable at
tablet widths. The final grid uses two columns from `48rem` and switches to four
only at `64rem`. This gives the text more room between the mobile and desktop
layouts. I learned to choose breakpoints around the space the content needs.

Flexible tracks also need flexible content. The four-column Tailwind utility
generates:

```css
grid-template-columns: repeat(4, minmax(0, 1fr));
```

Combining those tracks with `min-width: 0`, wrapping text, and automatic row
heights lets cards grow when text becomes larger. Clamping lines would hide part
of a review, so the complete content remains visible instead.

Another challenge was placing Kira's card across two desktop rows while keeping
her testimonial last on mobile. Keeping Daniel, Jonathan, Jeanette, Patrick, and
Kira in that HTML order lets the mobile layout follow the source naturally.
Grid placement handles the desktop arrangement without duplicating cards. This
showed me why visual positioning and the document's reading order need to be
considered separately.

### Continued development

The next improvement I would explore is self-hosting Barlow Semi Condensed in
the two weights used here, 500 and 600. This would remove the Google Fonts
request. I would compare font loading and layout stability before and after the
change at mobile and desktop widths.

Further work for this solution includes:

- Manually checking heading navigation and testimonial order with a screen reader.
- Checking browser zoom and visual accuracy against the challenge design.
- Deploying the current Tailwind implementation and checking it against the screenshots.

## Links

- [Live demo — earlier vanilla CSS implementation](https://pettik-testimonials-grid-section.netlify.app/)
- [Source code — current Tailwind CSS implementation](https://github.com/pettik/FrontendMentor--testimonials-grid-tailwind-css)
- [Frontend Mentor challenge](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7)

> **Deployment note:** The Netlify demo was checked on 27 November 2026
> and returned HTTP 200. It hosts the earlier vanilla CSS implementation.
> The screenshots above show this repository's Tailwind CSS version.
> Redeploy this repository to update the public demo to match these screenshots.

## Useful resources

- [Tailwind CSS — Responsive Design](https://v3.tailwindcss.com/docs/responsive-design)
  — Mobile-first responsive utilities and breakpoints.

- [Tailwind CSS — Adding Custom Styles](https://v3.tailwindcss.com/docs/adding-custom-styles)
  — Creating reusable components and custom styles.

- [MDN — CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
  — Understanding grid-based layouts.

- [MDN — grid-template-columns](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/grid-template-columns)
  — Flexible column sizing and the minmax() function.

## Author

**Petr Bednarski**

- GitHub — [@pettik](https://github.com/pettik)
- Frontend Mentor — [@pettik](https://www.frontendmentor.io/profile/pettik)

## Acknowledgments

- [Frontend Mentor](https://www.frontendmentor.io/)
  for providing the challenge, design, and assets.

- [Brad Traversy — Tailwind CSS From Scratch](https://www.traversymedia.com/tailwind-css-course)
  for the original Tailwind CSS course implementation and inspiration.
