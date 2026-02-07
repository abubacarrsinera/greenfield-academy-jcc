**Project Overview**

- **Purpose:** A small static site for Greenfield Academy. The workspace contains the main pages and a single stylesheet (`master.css`) that controls layout and look.

**Files (overview)**

- **File:** [index.html](home.html) : Entry/home page with hero, features, and program highlights.
- **File:** [about.html](about.html) : School history, mission, vision, and content with an image and two-column layout.
- **File:** [program.html](program.html) : Programs listing (primary/secondary) and details.
- **File:** [gallery.html](gallery.html) : Photo gallery grid of campus and activities.
- **File:** [contact.html](contact.html) : Contact info and contact form block.
- **File:** [master.css](master.css) : Single stylesheet containing variables, layout rules, hero, buttons, footer, and responsive helpers.

**How the HTML files are structured (common pattern)**

- **HTML structure:** Each page uses the same top-level layout: navigation (`nav.navbar`) → hero section (`section.hero` or `section.hero hero-<variant>`) → page-specific sections → footer (`footer.footer`).
- **Navigation:** `nav.navbar` contains `.nav-container`, `.logo`, and `.nav-menu` (an unordered list of links). Active page links get an `active` class on the `<a>` element.
- **Hero:** The hero block uses `.hero` plus an optional variant like `.hero-about`, `.hero-gallery`, or `.hero-contact` to change the background image while reusing the same overlay and content styles.
  - Structure inside hero:
    - `.hero-overlay` — semi‑transparent overlay that sits on top of the background image (for contrast)
    - `.hero-content` — holds the heading, subtitle, and optional buttons. This is positioned above the overlay with `z-index: 1`.
- **Sections:** Main page content uses semantic `<section>` elements and internal `.container` wrappers to limit width and add horizontal padding.
- **Footer:** `footer.footer` uses a grid (`.footer-container`) with 3–4 columns and a `.footer-bottom` row for copyright.

**Important HTML notes & best practices**

- **Consistent classes:** Use the same class names across pages (eg. `hero`, `hero-overlay`, `hero-content`) so a single CSS rule can style all pages.
- **Hero background variants:** Add a page-specific class (eg. `hero-about`) to change only the background image. Keep overlay/spacing consistent by not changing inner structure.
- **Accessible images:** For images inside content, always include meaningful `alt` text (already present in the repo). For decorative hero backgrounds, do not rely on images for content — ensure text contrast via overlay.
- **Active nav link:** Mark the current page link with `class="active"` to provide visual feedback.

**`master.css` — structure and key rules**

- **Root variables:** At the top (`:root`) you’ll find color variables (`--primary-dark`, `--secondary`, `--white`), spacing (`--sm`, `--md`, etc.), and `--transition`. Use these variables to keep styles consistent.
- **Reset & base:** Universal selector `*` sets box-sizing, margin/reset; `body` sets font stack and base text color.
- **Typography:** Headings use the `Fredoka One` font and the body uses `Nunito`. Head sizes are declared for `h1`, `h2`, `h3`, etc.
- **Hero section:** Key properties are:
  - `background-image:` layered gradient + image (gradient to darken image)
  - `background-position: center; background-size: cover; background-repeat: no-repeat;`
  - `min-height` controls tallness (changed from 500px to 350px in this project to reduce vertical padding)
  - `.hero-overlay` provides a semi-transparent color layer for readable text
  - `.hero-content` holds centered content with a `max-width` to prevent overly wide text lines
- **Hero variants:** Page-specific classes (e.g., `.hero-about`, `.hero-gallery`, `.hero-contact`, `.hero-programs`) override only the `background-image` while inheriting the rest of `.hero` rules.
- **Buttons (`.btn`, `.btn-primary`):** Reusable button rules with padding, border-radius, hover transforms and color variables.
- **Footer:** `.footer` sets dark background and uses CSS Grid for responsive columns (`grid-template-columns: repeat(auto-fit, minmax(250px, 1fr))`). Footer links use a subtle hover color change.

**Common issues you may encounter and how to fix them**

- **Hero image too large/too tall:** Change `min-height` on `.hero` (e.g., `min-height: 350px;`) or use media queries to reduce height for small screens:

```css
@media (max-width: 768px) {
  .hero {
    min-height: 260px;
  }
  .hero-content h1 {
    font-size: 1.6rem;
  }
}
```

- **Background image alignment or cropping:** Use `background-position` to focus important areas (e.g., `background-position: 20% center;`) or crop the source image so the focal point centers.
- **Low text contrast on hero:** Increase overlay opacity (`background: rgba(6,95,70,0.6)`) or use a stronger gradient to darken the image.
- **Footer looks different than design:** Verify the `.footer` markup matches the CSS selectors (4 `.footer-column` children inside `.footer-container`). Confirm `footer` is placed before `</body>` and that there are no accidental overrides later in the CSS.

**How to add or change a hero image safely**

- Add your image to the `images/` folder.
- Add/update a variant class in the page markup, for example [about.html](about.html) uses `<section class="hero hero-about">`.
- In `master.css`, add or update the variant block like:

```css
.hero-about {
  background-image:
    linear-gradient(rgba(6, 95, 70, 0.7), rgba(6, 95, 70, 0.7)),
    url("images/your-image.jpg");
  background-position: center;
  background-size: cover;
  background-repeat: no-repeat;
}
```

**Small tips for hand-coding**

- Keep a consistent indentation and place page-specific content inside semantic `<section>` tags.
- Use the variables in `:root` for colors and spacing instead of hard-coded values.
- Test pages at several viewport widths and use `max-width` containers to avoid extremely long line lengths.
- When debugging visuals, temporarily set borders (e.g., `outline: 1px dashed red;`) to see element bounds.

**Where to make quick edits (practical examples)**

- Change hero height: edit `.hero { min-height: 350px; }` in [master.css](master.css).
- Change the image on About page: edit the URL inside `.hero-about { background-image: ... }`.
- Change footer contact email: open [about.html](about.html) or [contact.html](contact.html) and update the `<p>` containing the email.

**Next steps you might want to do**

- Add responsive tweaks (smaller hero font + height for mobile) — I can add these if you like.
- Add small utility classes (e.g., `.container`, `.sr-only`) for reusability.

If you want, I can now add responsive hero rules and a few HTML comments inside each page to make hand-editing easier — tell me which page to prioritize.
