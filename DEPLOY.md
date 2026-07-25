# 🚀 How to Put Your Website Live on the Internet
## Tadesse Woldetsadik — Financial Trainer Website

---

## What You Will Get

- A real website address like: **https://tadesse-woldetsadik.netlify.app**
- Works in any browser (Chrome, Safari, Firefox, Edge) on any device
- Automatic HTTPS padlock — visitors see your site as secure
- Free forever for a static website
- Later you can connect a custom domain like **www.tadessefinancial.com**

---

## STEP 1 — Create a Free Netlify Account

1. Open your browser and go to: **https://netlify.com**
2. Click **"Sign up"** (top right)
3. Choose **"Sign up with Email"**
4. Enter your email address and create a password
5. Check your email and click the confirmation link Netlify sends you
6. You are now logged in to Netlify

---

## STEP 2 — Deploy Your Website (Drag & Drop)

This is the easiest method — no technical knowledge needed.

1. Log in to Netlify at **https://app.netlify.com**
2. You will see your Netlify dashboard
3. At the bottom of the page look for the box that says:
   **"Want to deploy a new site without connecting to Git? Drag and drop your site output folder here"**
4. Open File Explorer on your computer
5. Navigate to: `C:\Users\habti\OneDrive\Documents\kiro\`
6. Find the folder named **`financial-training`**
7. **Drag the entire `financial-training` folder** and drop it onto that Netlify box
8. Wait about 10–20 seconds while Netlify uploads your files
9. Netlify will show you a URL like: `https://random-name-123.netlify.app`

✅ **Your website is now live on the internet with HTTPS!**

---

## STEP 3 — Rename Your Website URL

The auto-generated URL looks random. Here is how to make it nicer:

1. In Netlify, click your new site
2. Click **"Site configuration"** in the left menu
3. Click **"Change site name"**
4. Type: `tadesse-woldetsadik`
5. Click **Save**
6. Your new URL will be: **https://tadesse-woldetsadik.netlify.app**

---

## STEP 4 — Update the QR Code URL

Now that you have a real URL, update it in your website:

1. Open the file: `js/main.js` in Kiro or any text editor
2. Find this line near the top of the `generateQR` function call in `contact.html`:
   ```
   const url = window.location.href...
   ```
   The QR code already reads the current page URL automatically — no change needed!
   But if you want it to always point to your homepage, find this line in `js/main.js`:
   ```javascript
   const url = window.location.href.replace('contact.html', 'index.html');
   ```
   Replace it with your actual URL:
   ```javascript
   const url = 'https://tadesse-woldetsadik.netlify.app';
   ```
3. Save the file
4. Re-deploy (see Step 5 below)

---

## STEP 5 — How to Update Your Website After Changes

Every time you add files, update content, or make changes:

1. Open File Explorer
2. Navigate to `C:\Users\habti\OneDrive\Documents\kiro\`
3. Go to Netlify → your site → click **"Deploys"** tab
4. Drag and drop the **`financial-training`** folder again onto the deploy area
5. Netlify replaces the old version — your site is updated in seconds

---

## STEP 6 — How to Upload New PDFs and Presentations

1. Save your document as a PDF
   - In PowerPoint: File → Save As → PDF
   - In Word: File → Save As → PDF
2. Name it with lowercase letters and hyphens, no spaces:
   - ✅ `retirement-workshop-slides.pdf`
   - ❌ `Retirement Workshop Slides.pdf`
3. Copy the PDF file into the `financial-training\resources\` folder
4. Open `resources.html` and copy one of the existing resource card blocks
5. Update the title, description, and download link to your new file:
   ```html
   <a href="resources/retirement-workshop-slides.pdf" ... download>
   ```
6. Save `resources.html`
7. Re-deploy the whole folder to Netlify (Step 5 above)

---

## STEP 7 — Get a Custom Domain (Optional)

If you want **www.tadessefinancial.com** instead of netlify.app:

1. Buy a domain at **https://namecheap.com** or **https://godaddy.com**
   - A .com domain costs about $10–15/year
2. In Netlify → your site → **"Domain management"**
3. Click **"Add custom domain"**
4. Type your domain name and follow Netlify's instructions
5. Netlify will guide you through pointing your domain to your site
6. HTTPS is automatic — Netlify sets it up for free

---

## QUICK REFERENCE

| Task | Where |
|---|---|
| Deploy / update site | netlify.com → drag & drop folder |
| Change site name | Netlify → Site configuration → Change site name |
| Add PDF files | Put in `resources/` folder → update `resources.html` → re-deploy |
| Custom domain | Netlify → Domain management |
| View live site | https://tadesse-woldetsadik.netlify.app |

---

## Your Website Files Summary

```
financial-training/
├── index.html          ← Homepage
├── workshops.html      ← All 11 workshop topics
├── resources.html      ← Downloads & presentations
├── finance101.html     ← 4-step intake form
├── about.html          ← Your profile & mission
├── contact.html        ← Contact form + QR code
├── netlify.toml        ← Hosting configuration
├── styles/
│   └── main.css        ← All styling (green theme)
├── js/
│   └── main.js         ← Interactivity & QR code
└── resources/
    ├── README.txt      ← Instructions for this folder
    ├── finance-101-slides.pdf        ← ADD YOUR FILE HERE
    ├── workshop-overview.pdf         ← ADD YOUR FILE HERE
    ├── budgeting-guide.pdf           ← ADD YOUR FILE HERE
    ├── debt-management-guide.pdf     ← ADD YOUR FILE HERE
    ├── monthly-budget-worksheet.pdf  ← ADD YOUR FILE HERE
    ├── retirement-planner.pdf        ← ADD YOUR FILE HERE
    ├── workshop-flyer.pdf            ← ADD YOUR FILE HERE
    └── finance101-form.pdf           ← ADD YOUR FILE HERE
```

---

## Need Help?

If you get stuck at any step, bring this file back to Kiro and ask for help.
The most common issue is forgetting to include the entire `financial-training`
folder when dragging to Netlify — make sure the whole folder goes in, not
individual files.
