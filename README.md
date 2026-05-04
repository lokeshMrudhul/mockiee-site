# Mockiee — Landing Page

> Practice real. Land the job.

India's affordable mock interview platform connecting job seekers with verified industry experts.

---

## Folder Structure

```
mockiee-site/
├── index.html                        ← Main landing page (edit this)
├── favicon.ico                       ← Browser tab icon
├── favicon.svg                       ← Modern browser favicon
├── README.md                         ← This file
└── assets/
    └── images/
        ├── logo-icon.svg             ← App icon (use in web app)
        ├── logo-wordmark-light.svg   ← Logo for light backgrounds
        ├── logo-wordmark-dark.svg    ← Logo for dark backgrounds/footer
        ├── logo-icon-32x32.png
        ├── logo-icon-64x64.png
        ├── logo-icon-128x128.png
        ├── logo-icon-256x256.png
        ├── logo-icon-512x512.png     ← Play Store icon
        ├── logo-icon-1024x1024.png   ← App Store icon (iOS)
        ├── logo-wordmark-light.png
        └── logo-wordmark-dark.png
```

---

## Step 1 — Push to GitHub

1. Go to [github.com](https://github.com) → Sign in → Click **New repository**
2. Name it `mockiee-site` → Keep it **Public** → Click **Create repository**
3. On your computer, open terminal in this folder and run:

```bash
git init
git add .
git commit -m "Initial Mockiee landing page"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/mockiee-site.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

> **No terminal?** Use [github.com](https://github.com) → drag and drop all files directly into the repo. Done.

---

## Step 2 — Deploy on Netlify (Free)

Netlify hosts your site AND automatically collects emails. No backend needed.

1. Go to [netlify.com](https://netlify.com) → **Sign up free** (use your GitHub account)
2. Click **Add new site** → **Import an existing project**
3. Choose **GitHub** → Select `mockiee-site` repo
4. Leave all settings as default → Click **Deploy site**
5. Netlify gives you a URL like `https://mockiee-xyz.netlify.app` in ~30 seconds

**Your emails are now being collected automatically.**
To see them: Netlify dashboard → Your site → **Forms** tab → click `waitlist-hero` or `waitlist-bottom`

---

## Step 3 — Point GoDaddy Domain to Netlify

### In Netlify:
1. Go to **Site settings** → **Domain management** → **Add custom domain**
2. Type your domain: `mockiee.com` → Click **Verify** → **Add domain**
3. Netlify will show you two nameserver values like:
   ```
   dns1.p03.nsone.net
   dns2.p03.nsone.net
   dns3.p03.nsone.net
   dns4.p03.nsone.net
   ```
   Copy all four of these.

### In GoDaddy:
1. Log in to [godaddy.com](https://godaddy.com) → **My Products** → Find your domain → Click **DNS**
2. Scroll down to **Nameservers** section → Click **Change**
3. Select **Enter my own nameservers (advanced)**
4. Paste in the four Netlify nameserver values one by one
5. Click **Save** → Confirm

⏳ Wait 10–30 minutes (sometimes up to 24 hours). Your site will be live at `mockiee.com`.

### Enable HTTPS (SSL) — Free:
Back in Netlify → **Domain management** → **HTTPS** → Click **Verify DNS configuration** → **Provision certificate**
Your site will be `https://mockiee.com` with the padlock. ✅

---

## Email Notifications

Every time someone signs up, Netlify can email you instantly:

1. Netlify dashboard → **Site settings** → **Forms** → **Form notifications**
2. Click **Add notification** → **Email notification**
3. Enter your email → Save

You'll get an email every time someone joins the waitlist.

---

## Updating the Site

Any time you push changes to GitHub, Netlify auto-deploys in ~30 seconds.

```bash
git add .
git commit -m "Updated hero text"
git push
```

That's it. No FTP. No manual uploads.

---

## Things to Update in index.html Before Going Live

| Line | What to change |
|------|----------------|
| Hero stats | Replace `500+`, `₹299`, `10+` with your real numbers (or remove the stats section) |
| `og:image` meta tag | Replace with a real screenshot at 1200×630px |
| Footer year | Update `© 2025` if needed |
| `<link rel="canonical">` | Already set to `https://www.mockiee.com/` ✅ |

---

## Brand Colors

| Name | Hex |
|------|-----|
| Primary Blue | `#1a5cff` |
| Teal / Accent | `#00c896` |
| Navy / Dark | `#0a0f1e` |
| Muted Text | `#6b7280` |
| Light BG | `#f4f6ff` |

---

Made with ❤️ for Mockiee. India's interview prep platform.
