# InfocusGlobal Website - Documentation

## Overview

InfocusGlobal is a premier AI consulting firm website hosted on Netlify with the domain **https://ifgusa.ai/**. The site is a static HTML/CSS/JS website deployed via GitHub auto-deploy.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Hosting | Netlify |
| Domain | ifgusa.ai |
| Version Control | GitHub (Nagesh05221981/InfocusGlobal) |
| Forms | Netlify Forms |
| Deployment | Auto-deploy on git push to main branch |

---

## Site Structure

```
InfocusGlobal/
├── index.html              # Homepage
├── about.html              # About Us page
├── services.html           # Services offered
├── industries.html         # Industries served
├── team.html               # Team page
├── contact.html            # Contact page with form
├── styles.css              # Main stylesheet
├── script.js               # JavaScript (navigation, form handling)
├── brain-ai-icon.svg       # Logo (SVG source)
├── brain-ai-icon.webp      # Logo (WebP, used on site)
├── ai-chip-icon.svg        # AI chip icon
├── infocusglobal-linkedin-logo.jpg    # LinkedIn profile image (1200x1200)
├── infocusglobal-linkedin-banner.jpg  # LinkedIn banner image (1584x396)
└── DOCUMENTATION.md        # This file
```

---

## Pages

### 1. Homepage (index.html)
- Hero section with brain AI logo
- Company capabilities overview
- Call-to-action sections

### 2. About (about.html)
- Company overview: Founded in **2016**
- Headquartered in **Denver, Colorado**
- Serves **leading companies in the US** and mid-market enterprises
- Specialties: Machine Learning, NLP, Computer Vision

### 3. Services (services.html)
- Machine Learning
- AI Integrations
- APIs
- No Code & Low Code AI
- AI Readiness
- Chatbots
- Custom AI Development
- Model Fine Tuning

### 4. Industries (industries.html)
- Industries served by InfocusGlobal

### 5. Team (team.html)
- Team member profiles

### 6. Contact (contact.html)
- Contact information
- Contact form (Netlify Forms integrated)

---

## Contact Information

| Field | Value |
|-------|-------|
| Address | 5040 S Wenatchee Cir, Aurora, CO 80015, US |
| Phone | +1 (720) 280-6001 |
| Email | info@ifgusa.ai |

---

## Netlify Configuration

### Hosting & Deployment
- **Site name:** infocusglobal
- **Repository:** GitHub - Nagesh05221981/InfocusGlobal
- **Branch:** main
- **Auto-deploy:** Enabled - site rebuilds automatically on every push to main

### Netlify Forms
The contact page uses Netlify Forms to capture visitor inquiries.

#### How it works:
1. The `<form>` tag has the `data-netlify="true"` attribute and `name="contact"`
2. JavaScript in `script.js` handles form submission via `fetch()` POST to Netlify
3. On success: Shows "Message Sent!" with green button
4. On error: Shows "Error. Try again." with red button
5. Form resets after 3 seconds

#### Form fields:
- First Name (required)
- Last Name (required)
- Work Email (required)
- Phone
- Company (required)
- Service of Interest (dropdown)
- Estimated Project Budget (dropdown)
- Project Description (required)

#### Email notifications:
- **Recipient:** info@ifgusa.ai
- **Subject line:** "New inquiry from InfocusGlobal website"
- **Spam filtering:** Enabled via Netlify
- **Notifications sent from:** formresponses@netlify.com

#### Form detection:
- Enabled in Netlify dashboard under Forms > Settings
- Netlify scans for forms on each deploy

---

## Branding

### Logo
- **Primary logo:** brain-ai-icon.webp (brain with gears - pink neural side + blue gears side)
- **SVG version:** brain-ai-icon.svg (blue wireframe brain with AI chip)
- Used in navbar across all pages and hero section on homepage

### Tagline
- **"Your Path to Super Intelligence"**

### Colors (from website theme)
- Dark navy background: #0a1628
- Blue accent: #3b82f6
- Cyan accent: #06b6d4
- Light blue: #60a5fa

---

## LinkedIn Assets

### Profile Logo
- **File:** infocusglobal-linkedin-logo.jpg
- **Size:** 1200x1200 pixels
- **Background:** White
- **Content:** Brain + gears AI logo centered

### Banner
- **File:** infocusglobal-linkedin-banner.jpg
- **Size:** 1584x396 pixels
- **Background:** Light blue (#DBEAFE)
- **Content:** "Your Path to Super Intelligence" text, shifted right to avoid profile photo overlap

### LinkedIn Company Details
| Field | Value |
|-------|-------|
| Company name | InfocusGlobal LLC |
| Tagline | Your Path to Super Intelligence |
| Industry | IT Services and IT Consulting |
| Type | Privately Held |
| Website | https://ifgusa.ai/ |
| Specialties | AI Consulting, Machine Learning, Intelligent Automation, AI Strategy, Data Analytics, Digital Transformation |

---

## Git History

| Commit | Description |
|--------|-------------|
| 5eec23e | Initial commit: InfocusGlobal AI consulting website |
| 22e11b7 | Update about page (2014→2016, Fortune 500→leading US companies) and add LinkedIn images |
| 8a77af1 | Update contact page with real address, phone, and email |
| 7f0884c | Enable Netlify Forms on contact page |
| 4251ac4 | Add custom email subject line for Netlify form notifications |
| ddb5ab7 | Fix contact form to actually submit to Netlify Forms |

---

## How to Update the Website

1. Make changes to files locally
2. Stage and commit: `git add <files> && git commit -m "description"`
3. Push to GitHub: `git push origin main`
4. Netlify auto-deploys within 1-2 minutes
5. Changes are live at https://ifgusa.ai/

---

## Troubleshooting

### Form not submitting
- Ensure `data-netlify="true"` is on the `<form>` tag
- Ensure `script.js` uses `fetch('/')` POST to submit form data
- Check Netlify dashboard > Forms for detected forms

### Not receiving email notifications
- Check Netlify dashboard > Forms > Notifications
- Ensure info@ifgusa.ai is confirmed as a notification recipient
- Check spam folder for emails from formresponses@netlify.com

### Site not updating after push
- Verify push was successful: `git log --oneline`
- Check Netlify dashboard > Deploys for build status
- Ensure auto-deploy is enabled and connected to the correct branch (main)
