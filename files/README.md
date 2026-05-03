# Eman Fawzy — Architect Portfolio
## Project Structure & Usage Guide

---

## STAGE 1: Local Editor Version (portfolio_eman.html)

A single self-contained HTML file with a built-in admin editor panel.

### How to Open the Editor

**Method 1 — Keyboard shortcut:**
Press `Ctrl + Shift + E` on any page

**Method 2 — URL parameter:**
Open the file, then add `?edit=1` to the URL:
`file:///path/to/portfolio_eman.html?edit=1`

**Default password:** `1234`
To change the password, search for `'1234'` in the JS and replace it.

---

### Editor Tabs

| Tab | What you can edit |
|---|---|
| **Content** | Name, title, intro, phone, email, location, WhatsApp, about text |
| **Design** | Fonts, colours (background, text, accent, surface), heading size, section spacing, layout columns |
| **Sections** | Add / Edit / Delete: Experience, Skills, Certificates, Education |
| **Animations** | Toggle animations on/off, speed, particles on/off, particle speed, cursor on/off, cursor size |
| **Files** | Upload CV (PDF), profile photo, certificate PDFs |

### Save & Export

- **Save to Browser** — Stores all changes in LocalStorage. Auto-loads on next visit.
- **Download Final Version** — Generates a clean HTML file with:
  - Editor panel completely removed
  - All your content baked in
  - Animations, styles, and data embedded
  - Ready for sharing or uploading anywhere

---

## STAGE 2: Netlify + Decap CMS Structure

```
/
├── index.html          ← Main portfolio (JSON-powered version)
├── content.json        ← All content (editable via CMS or text editor)
├── netlify.toml        ← Netlify config
├── admin/
│   ├── index.html      ← Decap CMS admin panel
│   └── config.yml      ← CMS field definitions
└── assets/
    ├── images/         ← Uploaded images
    └── files/          ← Uploaded PDFs / CVs
```

### Deploying to Netlify

1. Push this folder to a GitHub repository
2. Connect the repo to Netlify (netlify.com → "New site from Git")
3. Enable **Netlify Identity** in Site Settings → Identity
4. Enable **Git Gateway** in Identity → Services
5. Invite yourself as a CMS user (Identity → Invite users)
6. Visit `https://yoursite.netlify.app/admin` to edit content

### Updating Content (without CMS)
Simply edit `content.json` directly and push to GitHub.
Netlify will auto-deploy within 30 seconds.

---

## Language Support

- Default language: **English**
- Toggle button switches to **Arabic** with full RTL layout
- All Arabic strings are in `content.json` under `_ar` keys

---

## Notes

- No frameworks required — pure HTML/CSS/JavaScript
- Works offline (except Google Fonts)
- Mobile responsive
- Custom AutoCAD crosshair cursor
- Particle background with architectural dot-grid
