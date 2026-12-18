# Log Homes International — Public Website

Next.js 16 (App Router) + TypeScript + Tailwind CSS + Motion + Lenis + Resend.
Production public website for **Log Homes International** (Oman / GCC market expansion).

> **Dual-Repository Setup (Important for Developers / AI Assistants):**
> This project is the international companion to the Log Homes India codebase, kept in feature parity:
> - **Log Homes International (this repo):** `https://github.com/i-idea-lab/log-homes-international-public-website.git`
> - **Log Homes India:** `https://github.com/i-idea-lab/log-homes-india-public-website.git`
>
> When working on a new machine, clone **both** repositories into a shared parent folder (e.g., `Log Homes/log-homes-india` and `Log Homes/log-homes-international`). Mirror shared UI, interaction, and portfolio updates across both repos while preserving site-specific differences (Oman/Gulf copy, `2 Countries — India & Oman` stat, Muscat office details, and `+968` contact form default).

---

## Quick Start (New Machine Setup)

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/i-idea-lab/log-homes-international-public-website.git
cd log-homes-international-public-website
npm install
```

*(Recommended: also clone the sibling repo `https://github.com/i-idea-lab/log-homes-india-public-website.git` alongside it.)*

### 2. Environment Variables (Optional for UI Dev, Required for Live Contact Emails)

Copy `.env.local.example` to `.env.local`:

```bash
# macOS / Linux / Git Bash
cp .env.local.example .env.local

# Windows PowerShell
Copy-Item .env.local.example .env.local
```

- **Local UI work:** Dummy Cloudflare Turnstile test keys are already present in `.env.local.example`, so the site runs and builds cleanly out of the box without any secret keys.
- **Sending real emails:** Fill in `RESEND_API_KEY`, `CONTACT_TO_EMAIL`, `CONTACT_FROM_EMAIL`, and replace the dummy `NEXT_PUBLIC_TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY` in `.env.local` (and in Vercel project environment variables for production).
- **Note:** `.env.local` is gitignored.

### 3. Run & Build

```bash
npm run dev     # Starts local dev server at http://localhost:3000
npm run build   # Runs Next.js TypeScript check & production build
npm run start   # Serves the production build locally
npm run lint    # Runs Next.js linter
```

> **Build Requirement:** Requires internet access to `fonts.googleapis.com` at build/dev time (`next/font/google` fetches `Fraunces` and `Inter`).

---

## Pages & Routes

| Route | Description |
|---|---|
| `/` | Homepage: 3-banner auto-switching Hero, StatsStrip (`13+`, `2`, `27+`), Selected Work auto-scrolling carousel, Materials Teaser, CTA |
| `/about` | Brand story, Oman expansion context & Gulf climate section, **Three Principles** cards, and **About The Founder (Shoaib Shaikh)** with interactive portrait switcher |
| `/services` | 4 alternating top-aligned service showcases with deliverables, expandable timelines, and interactive **Build Scope Estimator** |
| `/projects` | Portfolio grid with client-side category filter (`All`, `Resort`, `Farmhouse`, `Private Residence`) |
| `/projects/[slug]` | Static project detail pages featuring a **3-second auto-rotating image carousel**, thumbnail strip, and **click-to-open Lightbox modal** |
| `/materials` | Materials & Craftsmanship details (kiln-dried timber, tongue-and-groove joinery, load-bearing frames) |
| `/process` | Interactive scroll-synced 5-stage Process Scrollytelling timeline + photography/SVG blueprint visual |
| `/gallery` | 20-photo architectural gallery with full-screen Lightbox modal |
| `/faqs` | Accordion FAQ page |
| `/contact` | Resend + Turnstile inquiry form (defaults to `OM` +968) and Muscat, Oman office listing |
| `/privacy-policy` | Privacy Policy (draft copy — pending legal review) |
| `/sitemap.xml` | Auto-generated via `app/sitemap.ts` |

---

## Key Implemented Features & Design Decisions

- **Homepage Hero (`components/Hero.tsx`):** Auto-switches every **3 seconds** across 3 banners (`hero-lake-villa.jpg`, `shambhala-bodhi-hero.jpg`, `shambhala-bodhi-exterior-hero.jpg`) with clickable bottom-right indicator dashes and scroll parallax. Backup hero assets (`hero-lake-villa-original.jpg`, `hero-lake-villa-ai-v1.jpg`) are preserved in `public/images/hero/`.
- **Compact Subpage Banners (`components/PageHero.tsx`):** Sized to stay under ~25–30% viewport height across all subpages so primary content appears above the fold.
- **Navigation (`components/Header.tsx`, `components/MobileMenu.tsx`):** Includes `Home` tab alongside `About`, `Services`, `Projects`, `Materials`, `Process`, `Gallery`, `FAQs`, and `Contact`.
- **Homepage Selected Work Carousel (`components/ProjectsGrid.tsx`):** Auto-scrolls every 3 seconds and loops back cleanly to the first card at the end.
- **Projects Portfolio (`lib/projects.ts`, `components/ProjectImageCarousel.tsx`):**
  - **StayVista at Shambhala Bodhi** (Pawna Lake, Lonavala) is listed first with 7 high-resolution photos.
  - Any project with `images.length > 1` renders inside `ProjectImageCarousel`: 3-second auto-rotate (pauses on hover or modal open), counter badge, prev/next buttons, thumbnail strip, and **click-to-open `Lightbox` modal** synced with the carousel index.
- **Gallery Order (`lib/gallery.ts`):** Curated into 20 tiles ordered as:
  1. **Oman International Expansion** photos (2 images)
  2. **Facebook Build & Resort** photos (10 cleaned architectural images)
  3. **Initial Curated Archive** photos (8 images)
- **About Page (`app/about/page.tsx`, `components/FounderPhotoSelector.tsx`):**
  - Simplified pillar cards (*Craftsmanship*, *Accountability*, *Longevity*) with enlarged display headings + *"Built For the Gulf"* Oman climate section.
  - **About The Founder** section for **Shoaib Shaikh** (*Founder & Managing Director*) currently renders `FounderPhotoSelector` with two candidate photos (`shoaib-shaikh-portrait.jpg` and `shoaib-shaikh-lakeside.jpg`) so the owner can choose which portrait to make permanent.
- **Services Page (`app/services/page.tsx`):** Clean vertical flow (no sticky jump-to-service sub-nav) with top-aligned (`items-start`) photography paired with each service section and an interactive Build Scope Estimator at the bottom.

---

## Internationalization Status (English Now, Arabic/RTL Later)

- Currently English-only so launch is not blocked on translated copy.
- Adding Arabic (`/en` & `/ar` routing, language switcher, and RTL logical CSS / mirrored layouts) is a future phase once approved Arabic copy is supplied.

---

## Motion & Interaction Layer

Built natively on `motion` (`^13.4.4`) and `lenis` (`^1.3.26`):

| Component | Purpose |
|---|---|
| `SmoothScroll.tsx` | Global Lenis smooth scrolling mounted in `app/layout.tsx` |
| `CustomCursor.tsx` | Pointer-fine spring-follow cursor (`"View"` state on cards/images) |
| `MagneticButton.tsx` | Magnetic hover pull on primary CTAs |
| `SplitHeading.tsx` | Masked word-by-word heading reveal |
| `Reveal.tsx` / `RevealImage.tsx` | Scroll-triggered reveal & curtain wipes (`prefers-reduced-motion` aware) |
| `TiltCard.tsx` | Subtle 3D perspective tilt on project cards |
| `ScrollProgressBar.tsx` | Top gold scroll progress bar |
| `NoiseOverlay.tsx` | Subtle fixed texture overlay |
| `Lightbox.tsx` | Shared full-screen photo modal (used by `/gallery` and `ProjectImageCarousel`) |

---

## Pending Owner Decisions & Pre-Launch Checklist

Search `PLACEHOLDER` in comments for remaining items before final public launch:

1. **Oman Office Address & Phone (`lib/offices.ts`):** Currently set to `"Office address pending — entity registration in progress"` and `"+968 00000000"`. Replace once Oman entity registration is finalized.
2. **Founder Portrait Selection (`components/FounderPhotoSelector.tsx`):** Owner is comparing **Option 1** (`shoaib-shaikh-portrait.jpg`) vs **Option 2** (`shoaib-shaikh-lakeside.jpg`) on `/about`. Once chosen, replace `FounderPhotoSelector` with a static single-image frame of the selected photo (or a newly supplied studio portrait).
3. **Production Contact Form Env Vars:** Set real `RESEND_API_KEY`, `CONTACT_TO_EMAIL`, `CONTACT_FROM_EMAIL`, `NEXT_PUBLIC_TURNSTILE_SITE_KEY`, and `TURNSTILE_SECRET_KEY` in Vercel before launch.
4. **Copy & Legal Review:** Confirm draft FAQ answers (`app/faqs/page.tsx`), Privacy Policy (`app/privacy-policy/page.tsx`), Founder narrative, and project metadata match approved business copy.

---

## Directory Structure

```text
app/
  layout.tsx            # Root layout, Google Fonts (Fraunces + Inter), global providers
  globals.css           # Brand tokens, overlays, reduced-motion fallbacks
  page.tsx              # Homepage
  about/                # About story, 3 principles, Built for the Gulf, Founder section
  services/             # Service showcases + interactive Build Scope Estimator
  projects/             # Filterable project index + [slug] detail pages
  materials/            # Timber materials & joinery
  process/              # Scroll-synced 5-stage process scrollytelling
  gallery/              # 20-image lightbox gallery
  faqs/                 # FAQ accordion
  contact/              # Contact form (+968 default) + Muscat office placeholder
  privacy-policy/       # Draft privacy policy
  sitemap.ts            # Dynamic XML sitemap
  api/contact/route.ts  # Contact submission endpoint (honeypot + rate limit + Turnstile + Resend)
components/             # Shared UI, motion primitives, carousels, and section blocks
lib/
  projects.ts           # Single source of truth for homepage carousel, /projects, and /projects/[slug]
  gallery.ts            # Ordered gallery items & captions
  offices.ts            # Muscat, Oman office details
  motion.ts             # Shared Motion animation variants
  cursor-context.tsx    # Custom cursor state provider
  country-codes.ts      # International calling-code list for phone input
  rate-limit.ts         # In-memory API rate limiter
public/
  logo.png              # Brand logo
  images/               # Organized static assets (hero/, about/, projects/, services/, materials/, gallery/)
```
