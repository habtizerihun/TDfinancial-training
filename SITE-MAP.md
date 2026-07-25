# 📁 SITE MAP — Tadesse Woldetsadik Financial Trainer Website
### https://tadesse-woldetsadik.netlify.app

---

## COMPLETE FOLDER STRUCTURE

```
financial-training/                   ← ROOT: drag this whole folder to Netlify
│
├── index.html                        ← 🏠 HOMEPAGE (always stays here at root)
├── netlify.toml                      ← ⚙️  Hosting config (HTTPS, redirects, headers)
├── DEPLOY.md                         ← 🚀 Step-by-step guide to go live on Netlify
├── SITE-MAP.md                       ← 📁 This file — full project guide
│
├── pages/                            ← 🌐 ALL WEBSITE PAGES
│   ├── workshops.html                ← All 11 workshop topics with descriptions
│   ├── resources.html                ← Downloads page — PDFs & presentations
│   ├── finance101.html               ← 4-step Finance 101 digital intake form
│   ├── about.html                    ← Your profile, mission, contact card
│   └── contact.html                  ← Contact form, QR code, scheduling
│
├── templates/                        ← 🗂️  YOUR TRAINING TEMPLATES (edit & print)
│   ├── index.html                    ← Template dashboard — open this first!
│   ├── workshop-template.html        ← Blank workshop page (edit in browser)
│   ├── flyer-template.html           ← Printable workshop flyer
│   ├── intake-form-template.html     ← Customizable client intake form
│   └── certificate-template.html    ← Completion certificate (print as PDF)
│
├── styles/
│   └── main.css                      ← 🎨 All styling — green & white theme
│
├── js/
│   └── main.js                       ← ⚡ Interactivity — menus, forms, QR code
│
├── images/                           ← 🖼️  Put your photos & logos here
│   └── (add your image files here)
│
└── resources/                        ← 📄 YOUR PDFs & PRESENTATIONS
    ├── README.txt                    ← Instructions for this folder
    ├── finance-101-slides.pdf        ← ← ADD YOUR FILE
    ├── workshop-overview.pdf         ← ← ADD YOUR FILE
    ├── budgeting-guide.pdf           ← ← ADD YOUR FILE
    ├── debt-management-guide.pdf     ← ← ADD YOUR FILE
    ├── monthly-budget-worksheet.pdf  ← ← ADD YOUR FILE
    ├── retirement-planner.pdf        ← ← ADD YOUR FILE
    ├── workshop-flyer.pdf            ← ← ADD YOUR FILE
    └── finance101-form.pdf           ← ← ADD YOUR FILE
```

---

## YOUR LIVE WEBSITE PAGES

| URL | File | What's On It |
|-----|------|--------------|
| `/` | `index.html` | Homepage — hero, 11 topics, Finance 101 CTA, testimonials |
| `/workshops` | `pages/workshops.html` | All 11 workshop topics with full descriptions |
| `/resources` | `pages/resources.html` | Download PDFs, presentations, worksheets |
| `/finance101` | `pages/finance101.html` | 4-step digital intake form (mirrors your PDF) |
| `/about` | `pages/about.html` | Your profile, mission, trainer card |
| `/contact` | `pages/contact.html` | Contact form, phone/email, QR code |
| `/templates` | `templates/index.html` | Your template library dashboard |

---

## YOUR TEMPLATE LIBRARY

Open `templates/index.html` in your browser to access all templates.

| Template | File | How to Use |
|----------|------|------------|
| 🗂️ Template Dashboard | `templates/index.html` | Start here — links to all templates |
| 📊 Workshop Page | `templates/workshop-template.html` | Click text to edit, print or save as PDF |
| 📣 Workshop Flyer | `templates/flyer-template.html` | Edit topics & contact info, print as flyer |
| 📋 Intake Form | `templates/intake-form-template.html` | Customize questions, print for paper use |
| 🏆 Certificate | `templates/certificate-template.html` | Type participant name & date, print & award |

### How to create a NEW custom workshop page:
1. Open `templates/workshop-template.html` in your browser
2. Click any text to edit it (title, topics, takeaways, etc.)
3. Click **"Copy Page HTML"** in the bottom toolbar
4. Open a text editor (Notepad), paste, and save as e.g. `pages/debt-workshop.html`
5. Add a link to it from `pages/workshops.html`
6. Re-deploy to Netlify

---

## YOUR RESOURCES FOLDER

To add a new PDF or presentation to your website:

```
STEP 1 → Save your document as PDF
         PowerPoint: File → Export → PDF
         Word:       File → Save As → PDF

STEP 2 → Name it with lowercase & hyphens (no spaces)
         ✅  my-retirement-slides.pdf
         ❌  My Retirement Slides.pdf

STEP 3 → Drop it into:
         financial-training/resources/

STEP 4 → Open pages/resources.html in Kiro
         Copy one resource card block and update:
           - h3 title
           - p description
           - href="..." to your new filename

STEP 5 → Re-deploy the financial-training folder to Netlify
```

---

## CONTACT INFORMATION (on every page)

| | |
|---|---|
| **Name** | Tadesse Woldetsadik |
| **Title** | Licensed Financial Trainer |
| **Phone** | 240-883-8622 |
| **Email 1** | thgebreal05@gmail.com |
| **Email 2** | tadesse05@yahoo.com |
| **Website** | https://tadesse-woldetsadik.netlify.app |
| **Tagline** | Let Us Build Strong Financial Foundation — Saving Your Future |

---

## QUICK EDITING REFERENCE

| What you want to change | Open this file |
|-------------------------|----------------|
| Homepage content | `index.html` |
| Workshop topics & descriptions | `pages/workshops.html` |
| Add/remove PDF downloads | `pages/resources.html` |
| Finance 101 form questions | `pages/finance101.html` |
| Your bio & profile info | `pages/about.html` |
| Contact form / QR code | `pages/contact.html` |
| Colors & fonts | `styles/main.css` |
| Form validation & QR logic | `js/main.js` |
| Create new workshop flyer | `templates/flyer-template.html` |
| Create new intake form | `templates/intake-form-template.html` |
| Award a certificate | `templates/certificate-template.html` |

---

## DEPLOY CHECKLIST

Before going live, verify:

- [ ] All your PDF files are in the `resources/` folder
- [ ] Your photo (optional) is in the `images/` folder
- [ ] You have a Netlify account at https://netlify.com
- [ ] Drag the entire `financial-training/` folder to Netlify
- [ ] Rename the site to `tadesse-woldetsadik`
- [ ] Confirm live URL: **https://tadesse-woldetsadik.netlify.app**
- [ ] Test all 6 pages in your browser
- [ ] Download QR code from the Contact page and save it

---

## KEY DESIGN DECISIONS

| Decision | Reason |
|----------|--------|
| Green & white color scheme | Matches your Finance 101 booklet and flyer |
| Pages in `pages/` folder | Keeps root clean — only homepage at root |
| Templates separate from pages | Templates are for editing/printing, not for visitors |
| PDFs in `resources/` folder | Easy to find, add, and manage |
| No build tools or frameworks | Open any file in a browser — no setup required |
| Netlify hosting | Free, HTTPS automatic, drag-and-drop deploy |

---

*Last updated: July 2026 — Tadesse Woldetsadik Financial Trainer Website*
