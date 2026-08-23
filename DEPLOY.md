# Riddim & Spice — Deployment Guide

## What You're Deploying

Two static web apps + 9 data files:

| Path | What It Is |
|------|-----------|
| `directory/index.html` | **Directory App** — 35 Caribbean restaurants, search, filters, comparison, link checker |
| `advisory/index.html` | **Advisory App** — Personalized wizard, dish comparisons, "If You Like X", guides, FAQ |
| `metro_vancouver_*.json` | 9 authoritative data files (directory, KB, logic, sources, queue, gaps, manifests) |

## Option 1: Netlify (Easiest — 2 minutes)

1. Go to [netlify.com](https://netlify.com) and sign in (free)
2. Drag the entire `output/` folder onto the Netlify deploy page
3. Done. You'll get a URL like `https://riddim-spice-abc123.netlify.app`
4. The root `/` will redirect to the Directory

**Or via CLI:**
```bash
npm install -g netlify-cli
netlify deploy --prod --dir=/mnt/agents/output/
```

## Option 2: Vercel (2 minutes)

1. Go to [vercel.com](https://vercel.com) and sign in (free)
2. Install Vercel CLI: `npm i -g vercel`
3. From the `output/` folder: `vercel --prod`
4. Done. URL like `https://riddim-spice.vercel.app`

## Option 3: GitHub Pages (5 minutes)

1. Create a new GitHub repo
2. Upload all files from `output/` to the repo root
3. Go to Settings → Pages → Source: Deploy from branch → main → / (root)
4. Your site will be at `https://yourusername.github.io/repo-name/directory/`

## Option 4: Firebase Hosting (3 minutes)

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# Select the output/ folder as public directory
firebase deploy
```

## Post-Deploy Smoke Test

After deploying, run through this checklist:

### Directory (`/directory/` or root `/`)
- [ ] Page loads showing 20 business cards
- [ ] Search "jerk" → shows Di Reggae Cafe, Riddim & Spice, Royals Jerk Spot
- [ ] Filter by City = "Surrey" → shows 6 businesses
- [ ] Filter by Status = "OPERATING" → excludes closed/unverified
- [ ] Filter by Verification = "VERIFIED_WITH_WARNINGS" → shows Jambo Grill, Calabash, Lion's Den
- [ ] Click a card → modal opens with full details, hours, dietary info
- [ ] Click "+ Compare" on 2 cards → compare bar appears at bottom
- [ ] Click "Compare Now" → side-by-side table with all attributes
- [ ] Click "Link Health Check" → shows URL validation results
- [ ] Click "→ Get food advice" → navigates to Advisory
- [ ] **Mobile:** swipe/scroll works, no horizontal clipping, cards stack vertically

### Advisory (`/advisory/`)
- [ ] Page loads with 8 scenario buttons
- [ ] Click "🆕 First Timer" → shows Riddim & Spice, Di Reggae Cafe, The Patty Shop
- [ ] Click "☪️ Halal" → shows CRITICAL warning about Jambo Grill
- [ ] Click "🔮 Wizard" tab → spice slider appears
- [ ] Select spice level 2 → click Next → dietary checkboxes
- [ ] Select "Vegetarian" → click Next → occasion picker
- [ ] Select "Family" → click Next → location picker
- [ ] Select "Surrey" → shows filtered dishes and businesses
- [ ] Click "⚖️ Compare" tab → select two dishes → comparison table appears
- [ ] Toggle to "Restaurants" → select two businesses → comparison table appears
- [ ] Click "🔄 If You Like" tab → select "BBQ / Smoked meats" → shows Jerk Chicken, Jerk Pork, Jungle Ribs
- [ ] Click "📖 Guides" tab → click through all 4 guides
- [ ] Click "❓ FAQ" tab → expand all 10 questions
- [ ] Click "← Browse the full Directory" → navigates to Directory
- [ ] **Mobile:** tabs scroll horizontally, wizard steps readable, buttons are tap-friendly

### Cross-Links
- [ ] From Directory, click "→ Get food advice" → lands on Advisory
- [ ] From Advisory, click "← Browse the full Directory" → lands on Directory

## Known Limitations

- **15 reserved business IDs** (business_021–035) are empty placeholders. Populate via fresh research.
- **3 CRITICAL verification items** need owner contact:
  - Jambo Grill halal certification
  - Trade Winds 2026 operating status
  - Calabash Bistro current hours
- **Link checker** is static URL validation only — does not perform live HTTP requests.

## File Structure

```
output/
├── directory/
│   └── index.html          ← Directory app (deploy this folder)
├── advisory/
│   └── index.html          ← Advisory app (deploy this folder)
├── metro_vancouver_directory.json
├── metro_vancouver_advisory_kb.json
├── metro_vancouver_decision_logic.json
├── metro_vancouver_source_registry.json
├── metro_vancouver_verification_queue.json
├── metro_vancouver_research_gaps.json
├── metro_vancouver_directory_human_readable.md
├── MANIFEST.json
├── MANIFEST.md
├── netlify.toml            ← Netlify config
├── vercel.json             ← Vercel config
└── DEPLOY.md               ← This file
```

## Support

If something breaks after deployment, check:
1. Are both `directory/` and `advisory/` folders uploaded?
2. Are the JSON data files in the same directory as the HTML files? (They should be — apps embed data directly)
3. Is the server serving `.html` files without requiring extensions?

---
*Built 2026-08-22. Stable IDs: business_001–business_035.*
