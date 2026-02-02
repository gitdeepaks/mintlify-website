## Mintlify Documentation Website – Desktop Recreation

This project is a **desktop-first, static HTML/CSS recreation** of the Mintlify documentation-style marketing page.
The focus is on **content structure, readability, and layout accuracy**, not on interactivity or responsiveness.

### Sections Implemented

- **Top Navigation Bar**
  Logo mark + brand text, primary nav links, and a primary “Start for free” call-to-action, similar to Mintlify’s top bar.

- **Hero Section**
  - Overline/eyebrow label (“Developer documentation”)
  - Main headline: “Documentation you’ll be proud to share.”
  - Supporting description text
  - Email input + primary CTA button
  - Large right-side visual representing a Mintlify-style docs window (sidebar + main content, pills, and feature grid)

- **Documentation Preview Section**
  - Left **sidebar-style navigation** with grouped headings: Get started, Organize, Create content
  - Right **main content** area with title, copy, and three cards describing structure/readability/search

- **Trusted By / Logos**
  - Eyebrow label (“Trusted by modern teams”)
  - Heading + supporting text
  - Row of logo-style pills (Vercel, Resend, Infisical, Monterey, MindsDB, Browserbase) to echo Mintlify’s customer logos section

- **Feature Highlights**
  Three **two-column rows** (text + visual), covering:
  - Themes & components (stacked theme cards visual)
  - Docs-as-code or web editor (editor window visual)
  - Analytics (analytics card with gradient bars)

- **Intelligent Assistant / UI Preview**
  - Copy describing “Documentation AI” and AI-native docs
  - Right-side large chat-style window with user and AI bubbles, code block, and an input bar to mimic Mintlify’s AI assistant UI

- **Enterprise Features Section**
  - Eyebrow, title, and short description
  - 4 feature blocks in a grid: **Security, Compliance, Single sign-on, SLAs & support**

- **Case Studies / Customer Stories**
  - Heading and intro text
  - 3 cards with gradient “image” areas and company/quote text for Vercel, Resend, Infisical

- **Final Call-To-Action**
  - Strong heading and description
  - Two CTA buttons: **“Start building for free”** and **“Talk to sales”**

- **Footer**
  - Brand block with logo mark + short description
  - Multi-column links: Product, Company, Resources, Legal
  - Bottom bar with copyright and legal links

### Fonts & Typography

Mintlify primarily uses a modern, clean sans-serif stack (similar to Inter / system fonts).
This recreation uses a **system UI stack** that closely matches the visual feel without external font dependencies:

```css
body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "SF Pro Text",
    "Inter", sans-serif;
}
```

- **Headings (`h1–h4`)**: Semi-bold, slightly tighter line-height and negative letter-spacing on `h1` to mirror Mintlify’s strong hero type.
- **Body text (`p`)**: Softer slate color with line-height ~1.6 for readability.
- **Eyebrow labels**: Small caps, wide letter-spacing, uppercased and colored with an indigo accent.
- **Buttons and pills**: Slightly smaller, semi-bold text with rounded “capsule” shapes.

### Color Palette

Colors are inspired by Mintlify’s dark theme and Tailwind’s extended palette:

- **Background & Surfaces**
  - `#020617` – Primary page background (very dark navy / slate)
  - `#111827` – Radial highlight in the main background and some cards
  - `#0B1120` – Alternate deep background for surface depth
  - `rgba(15, 23, 42, …)` – Used heavily for cards, sidebars, and chat bubbles

- **Text**
  - `#F9FAFB` – Primary heading text
  - `#E5E7EB` – High-contrast body text
  - `#9CA3AF` – Muted paragraphs and descriptions
  - `#6B7280` – Secondary labels, placeholders, and footer text

- **Accents**
  - `#4F46E5` – Indigo primary accent (buttons, bullets, gradients)
  - `#7C3AED` – Purple accent mixed into gradients
  - `#22D3EE` – Cyan accent for gradients and assistant badge
  - `#F97316`, `#EC4899`, `#22C55E` – Additional gradient stops used in hero brand mark and case study “images”

- **Borders & Dividers**
  - `rgba(55, 65, 81, 0.9)` / `rgba(31, 41, 55, 0.9)` – Subtle but clear separation between cards, sidebars, and major sections.

These colors and typography choices aim to **closely approximate Mintlify’s dark documentation aesthetic** while remaining fully static and CSS-only.

### Layout Notes

- **Desktop-first only**:
  No media queries or responsive behavior are implemented. The layout is tuned for a typical laptop/desktop viewport.

- **Max width container**:
  `max-width: 1120px` on the main `.container` matches the constrained content width of the Mintlify site.

- **Sidebar + content alignment**:
  The documentation preview and hero mock use **flex** and **grid** layouts to keep the sidebar and main content visually aligned, following Mintlify’s left-nav, right-content pattern.

- **Cards and stacking**:
  Many visuals (theme stack, analytics, hero window, assistant window, case study cards) use **borders, subtle gradients, and shadows** to recreate Mintlify’s layered, “card-based” appearance.

### How to Run Locally

1. Clone or download this repository.
2. Open `index.html` directly in your browser (double-click or drag into a browser window).
   - No build step, bundler, or JavaScript is required.







# mintlify-website
