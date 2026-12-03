# Fitnation Unisex Gym – Client Presentation Demo Website

A responsive, customer-facing gym website demo built for **Fitnation Unisex Gym**, located in Chutia, Ranchi, Jharkhand, India.

> **Demo Notice:** This is a frontend-only client presentation website. It does not include a backend server, admin dashboard, or live form transmission. Membership enquiries submitted in the demo form are stored locally in the visitor's browser via `localStorage`, and stock/generated fitness photography is used purely as representative demo imagery until replaced with verified gym photos.

## Business Details Included

- **Business Name:** Fitnation Unisex Gym (`FITNATION`)
- **Category:** Unisex Gym / Fitness Centre
- **Address:** Bade Pahadi Devnagar, Chuna Bhatta Road, near Aloo Godam, Chutia, Krishna Puri, Gosaintola, Ranchi, Jharkhand 834011, India.
- **Primary Contact:** `+91 62004 93996` (Phone & WhatsApp click-to-chat)
- **Additional Enquiry Number:** `7903529258`
- **Email:** `fitnationunisexgym@gmail.com`
- **Google Maps:** https://maps.app.goo.gl/WEQNNMxQQU8Mp9Js6
- **Listed Timings:** `6:00 AM – 12:00 PM` and `4:00 PM – 10:00 PM` *(presented as listed timings; full weekly schedule to be confirmed with the gym)*

## Key Features

- **Responsive Dark Athletic UI:** Built with `#090909` obsidian canvas, `#171717` charcoal surfaces, `#D71920` deep red accents, and `Barlow Condensed` + `Plus Jakarta Sans` typography.
- **Centralized Editable Content:** Business details, demo training features, membership cards (no invented prices), gallery items, and trainer placeholder slots live in `src/data/gymData.ts`.
- **Interactive Membership-to-Enquiry Flow:** Clicking **ENQUIRE NOW** on Monthly, Quarterly, or Annual membership cards smoothly scrolls to the enquiry form with the selected plan prefilled.
- **Validated Demo Enquiry Form:** Validates required fields including Indian mobile number format, stores sample submissions in `localStorage`, displays a confirmation screen, and offers a direct prefilled WhatsApp contact option.
- **Filterable Gallery & Lightbox:** Six local high-resolution gym images (hero + five separate gallery categories) with category tabs and keyboard-accessible lightbox preview.
- **Direct Contact & WhatsApp Integration:** Working `tel:`, `mailto:`, Google Maps, and floating WhatsApp click-to-chat links.

## Tech Stack

- React 19 + TypeScript
- Vite 8
- Tailwind CSS v4 (`@tailwindcss/vite`)
- Lucide React icons & Motion animations

## Local Development

No environment variables or API keys are required.

```bash
# 1. Install dependencies
npm install

# 2. Start the development server (http://localhost:3000)
npm run dev

# 3. Run TypeScript type checks
npm run lint

# 4. Build for production
npm run build

# 5. Preview the production build locally
npm run preview
```

## Deploying to Vercel

### Option 1: Deploy via Vercel Dashboard (Recommended)

1. Push this repository to GitHub, GitLab, or Bitbucket.
2. Log in to [Vercel](https://vercel.com/) and click **Add New → Project**.
3. Import your repository (`fitnation-gym-website`).
4. Confirm the detected build settings:
   - **Framework Preset:** `Vite`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
   - **Install Command:** `npm install`
5. No environment variables are needed — leave the Environment Variables section empty.
6. Click **Deploy**.

### Option 2: Deploy via Vercel CLI

```bash
# Install Vercel CLI globally (if not already installed)
npm install -g vercel

# Deploy a preview build
vercel

# Deploy to production
vercel --prod
```

## Customizing Before Going Live

- Update copy, verified features, pricing (once confirmed), and trainer profiles in `src/data/gymData.ts`.
- Replace the six representative images in `src/assets/images/` with confirmed Fitnation Unisex Gym photography and update their captions/paths in `src/data/gymData.ts`.
- Connect the enquiry form in `src/components/EnquirySection.tsx` to a real backend or form provider only when ready for production lead capture.
