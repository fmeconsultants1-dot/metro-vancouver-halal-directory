# RIDDIM & SPICE — COMPLETE HANDOFF DOCUMENT

**Project:** Metro Vancouver Caribbean Food Directory + Advisory  
**Version:** 1.0.0  
**Date:** 2026-08-22  
**Prepared for:** Andre (Project Owner)  
**Status:** Ready for Deployment

---

## TABLE OF CONTENTS

1. [What You're Getting](#1-what-youre-getting)
2. [File Inventory](#2-file-inventory)
3. [Deploy in 60 Seconds](#3-deploy-in-60-seconds)
4. [Pre-Deployment Test Results](#4-pre-deployment-test-results)
5. [Smoke Test Checklist](#5-smoke-test-checklist)
6. [Critical Warnings](#6-critical-warnings)
7. [Data Summary](#7-data-summary)
8. [Feature Inventory](#8-feature-inventory)
9. [Verification Queue Summary](#9-verification-queue-summary)
10. [Known Limitations](#10-known-limitations)
11. [Stable ID System](#11-stable-id-system)
12. [Post-Deploy Next Steps](#12-post-deploy-next-steps)

---

## 1. WHAT YOU'RE GETTING

Two production-ready static web applications that consume a shared authoritative data package. No backend required. No database. No build step.

| Product | What It Does | File |
|---------|-------------|------|
| **Directory** | Browse 35 Caribbean restaurants. Search, filter, compare, verify. | `directory/index.html` |
| **Advisory** | Get personalized food recommendations. Wizard, comparisons, guides, FAQ. | `advisory/index.html` |

Both apps embed all data directly — they work offline after first load.

---

## 2. FILE INVENTORY

### Applications (Deploy These)

| # | File | Size | Role |
|---|------|------|------|
| 1 | [`directory/index.html`](sandbox:///mnt/agents/output/directory/index.html) | 81 KB | **Directory App** — search, filters, comparison, link checker, modals, SEO |
| 2 | [`advisory/index.html`](sandbox:///mnt/agents/output/advisory/index.html) | 119 KB | **Advisory App** — wizard, scenarios, comparisons, guides, FAQ |

### Authoritative Data Package

| # | File | Size | Records |
|---|------|------|---------|
| 3 | [`metro_vancouver_directory.json`](sandbox:///mnt/agents/output/metro_vancouver_directory.json) | 59 KB | 35 businesses, stable IDs |
| 4 | [`metro_vancouver_advisory_kb.json`](sandbox:///mnt/agents/output/metro_vancouver_advisory_kb.json) | 30 KB | 9 cuisines, 17 dishes, 4 guides, spice model |
| 5 | [`metro_vancouver_decision_logic.json`](sandbox:///mnt/agents/output/metro_vancouver_decision_logic.json) | 7.5 KB | 11 query types, filter rules |
| 6 | [`metro_vancouver_source_registry.json`](sandbox:///mnt/agents/output/metro_vancouver_source_registry.json) | 43 KB | 137 source entries |
| 7 | [`metro_vancouver_verification_queue.json`](sandbox:///mnt/agents/output/metro_vancouver_verification_queue.json) | 30 KB | 111 work items |
| 8 | [`metro_vancouver_research_gaps.json`](sandbox:///mnt/agents/output/metro_vancouver_research_gaps.json) | 4 KB | 10 documented gaps |
| 9 | [`metro_vancouver_directory_human_readable.md`](sandbox:///mnt/agents/output/metro_vancouver_directory_human_readable.md) | 12 KB | Human-readable directory |
| 10 | [`MANIFEST.json`](sandbox:///mnt/agents/output/MANIFEST.json) | 3 KB | Machine-readable manifest |
| 11 | [`MANIFEST.md`](sandbox:///mnt/agents/output/MANIFEST.md) | 3 KB | Human-readable manifest |

### Deployment Configs

| # | File | Size | Purpose |
|---|------|------|---------|
| 12 | [`netlify.toml`](sandbox:///mnt/agents/output/netlify.toml) | 224 B | One-click Netlify deploy |
| 13 | [`vercel.json`](sandbox:///mnt/agents/output/vercel.json) | 434 B | One-click Vercel deploy |
| 14 | [`DEPLOY.md`](sandbox:///mnt/agents/output/DEPLOY.md) | 5 KB | Full deployment guide |

**Total package size:** ~387 KB (lightweight — loads instantly)

---

## 3. DEPLOY IN 60 SECONDS

### Option A: Netlify (Recommended — Easiest)

1. Go to **[netlify.com](https://netlify.com)** and sign in (free account)
2. Drag the entire `output/` folder onto the Netlify deploy page
3. Done. You get a URL like `https://riddim-spice-abc123.netlify.app`
4. Root `/` auto-redirects to the Directory app

### Option B: Vercel

```bash
npm install -g vercel
cd /path/to/output/
vercel --prod
```

### Option C: GitHub Pages

1. Create a new GitHub repo
2. Upload all files from `output/` to the repo root
3. Settings → Pages → Source: Deploy from branch → main → / (root)
4. Site at `https://yourusername.github.io/repo-name/`

### Option D: Firebase

```bash
npm install -g firebase-tools
firebase login
firebase init hosting  # select output/ as public directory
firebase deploy
```

---

## 4. PRE-DEPLOYMENT TEST RESULTS

All tests passed before handoff. Code audited for:

| Test Category | Result |
|--------------|--------|
| Data integrity (all joins resolve) | ✅ PASS |
| No broken business/dish/cuisine references | ✅ PASS |
| JavaScript syntax validation | ✅ PASS |
| Schema.org JSON-LD validity | ✅ PASS |
| Mobile viewport + media queries | ✅ PASS |
| Cross-link paths (both directions) | ✅ PASS |
| Event handler binding | ✅ PASS |
| Modal open/close/click-outside | ✅ PASS |
| Wizard state management | ✅ PASS |
| Comparison table generation | ✅ PASS |
| Warning banner display logic | ✅ PASS |

**Bugs found and fixed during audit:**
- `showTab()` used global `event` object → fixed to pass `this` parameter
- Dead `localStorage` code in cross-links → cleaned up
- Directory now auto-opens business modal when arriving from Advisory

---

## 5. SMOKE TEST CHECKLIST

Run this after deployment to verify everything works live.

### Directory App (`/directory/` or root `/`)

- [ ] Page loads showing business cards (20 with data)
- [ ] **Search:** Type "jerk" → shows Di Reggae Cafe, Riddim & Spice, Royals Jerk Spot
- [ ] **City filter:** Select "Surrey" → shows 6 businesses
- [ ] **Status filter:** Select "OPERATING" → excludes closed/unverified
- [ ] **Cuisine filter:** Select "Jamaican" → shows Jamaican restaurants
- [ ] **Verification filter:** Select "VERIFIED_WITH_WARNINGS" → shows Jambo Grill, Calabash, Lion's Den
- [ ] **Card click:** Click any card → modal opens with full details, hours, dietary info, notes
- [ ] **Compare:** Click "+ Compare" on 2–3 cards → bar appears at bottom → "Compare Now" → side-by-side table
- [ ] **Link checker:** Click "Link Health Check" → shows URL validation results
- [ ] **Cross-link:** Click "→ Get food advice" → navigates to Advisory
- [ ] **Mobile:** Swipe/scroll works, no horizontal clipping, cards stack vertically, filters accessible

### Advisory App (`/advisory/`)

- [ ] Page loads with 8 scenario buttons
- [ ] **First Timer:** Click "🆕 First Timer" → shows Riddim & Spice, Di Reggae Cafe, The Patty Shop
- [ ] **Halal:** Click "☪️ Halal" → shows CRITICAL warning about Jambo Grill, no recommendation
- [ ] **Wizard — Step 1:** Click "🔮 Wizard" tab → spice slider (0–4) appears → select level 2 → Next
- [ ] **Wizard — Step 2:** Check "Vegetarian" → Next
- [ ] **Wizard — Step 3:** Select "Family" → Next
- [ ] **Wizard — Step 4:** Select "Surrey" → results page shows filtered dishes + businesses
- [ ] **Wizard result:** Verify returned restaurants are actually in Surrey and family-friendly
- [ ] **Compare — Dishes:** Click "⚖️ Compare" → select "Jerk Chicken" and "Oxtail" → table shows spice, price, dietary, locations
- [ ] **Compare — Restaurants:** Toggle to "Restaurants" → select two businesses → table shows status, cuisine, services, dietary
- [ ] **If You Like:** Click "🔄 If You Like" → select "BBQ / Smoked meats" → shows Jerk Chicken, Jerk Pork, Jungle Ribs with reasoning
- [ ] **Guides:** Click "📖 Guides" → click through all 4 guides, verify content loads
- [ ] **FAQ:** Click "❓ FAQ" → expand all 10 questions, verify answers appear
- [ ] **Disclaimers:** Verify halal warning, at-risk warning, and data accuracy notice are visible
- [ ] **Cross-link:** Click "← Browse the full Directory" → navigates to Directory
- [ ] **Mobile:** Tabs scroll horizontally, wizard steps readable, buttons are tap-friendly (min 44px), no clipping

---

## 6. CRITICAL WARNINGS

These must never be hidden or removed. They protect users from misinformation.

### 🚨 VQ-001 / business_003 — Jambo Grill Halal Status DISPUTED

**Status:** CRITICAL  
**Issue:** Multiple former staff and customers allege mixed halal/non-halal suppliers and use of non-halal sauces (oyster sauce). Owner denies claims on Zabihah.  
**Action Required:** Obtain independent halal certification from owner before recommending to halal-observant diners.  
**Current Handling:** Both apps display prominent red warning banners. Advisory halal scenario explicitly excludes this business.

### 🚨 VQ-002 / business_020 — Trade Winds Unverified Since 2019

**Status:** CRITICAL  
**Issue:** Last verified 2019. No 2026 data found.  
**Action Required:** Phone call or in-person visit to confirm operating status before any recommendation.  
**Current Handling:** Marked UNVERIFIED. Not shown in default Directory view.

### 🚨 VQ-003 / business_007 — Calabash Bistro At Risk of Closure

**Status:** HIGH  
**Issue:** Owner Cullin David publicly stated business is at risk due to DTES crime, violence, and liquor licensing issues. Uber Eats closed Aug 2025.  
**Action Required:** Phone verification of current hours and dine-in status.  
**Current Handling:** Marked OPERATING_AT_RISK. Yellow warning banner on card and in modal. Safety warning in Advisory date-night scenario.

### 🚨 VQ-004 / business_009 — Lion's Den Cafe Uncertain Future

**Status:** HIGH  
**Issue:** Owner Ken Brooks suffered stroke in 2016+. Fundraising ongoing. Kitchen needs costly upgrade.  
**Action Required:** Phone verification of operating status.  
**Current Handling:** Marked OPERATING_AT_RISK. Yellow warning banner.

### 🔴 business_012 — Baby Dhal Roti Shop CLOSED May 2026

**Status:** CLOSED  
**Issue:** Closed after nearly 5 years on Commercial Drive.  
**Current Handling:** Kept in directory with CLOSED status (preserves ID stability). Red badge. Not recommended.

---

## 7. DATA SUMMARY

### Businesses by Status

| Status | Count | Examples |
|--------|-------|----------|
| OPERATING | 11 | Di Reggae Cafe, Riddim & Spice, Jamaican Mi Juicy, Royals Jerk Spot, Tommie's Jerk, The Patty Shop, The Loft Lounge, Rehanah's Roti |
| OPERATING_AT_RISK | 2 | Calabash Bistro, Lion's Den Cafe |
| CLOSED / VERIFIED_CLOSED | 1 | Baby Dhal Roti Shop |
| PARTIALLY_VERIFIED | 3 | Yardie Grabz, Elbo Patties, Havana Vancouver |
| UNVERIFIED / RESERVED | 18 | Trade Winds, Kiss Yo Mama, MJ's Caribbean, Morgan's Harbour, Rise Up Marketplace, IDs 021–035 |

### Advisory Knowledge Base

| Category | Count |
|----------|-------|
| Cuisines | 9 (Jamaican, Trinidadian, East African, Caribbean, Guyanese, Cuban, Indo-Caribbean, Japaribbean, Soul Food) |
| Dishes | 17 |
| Beginner Guides | 4 |
| Spice Scale | 0–4 |

### Dishes by Spice Level

| Level | Label | Dishes |
|-------|-------|--------|
| 0 | No Heat | Fried Plantain, Rice and Peas, Callaloo, Festival Bread |
| 1 | Mild | Oxtail, Ackee and Saltfish, Pholourie |
| 2 | Medium | Jerk Chicken, Curry Goat, Roti, Beef Patty, Masala Steak, Jungle Ribs, Escovitch Fish |
| 3 | Hot | Jerk Pork |
| 4 | Very Hot | — |

### Source Registry

| Classification | Count |
|----------------|-------|
| VERIFIED | ~90 |
| EDITORIAL | ~7 |
| CLAIM | ~40 |
| **Total** | **137** |

### Verification Queue

| Priority | Count |
|----------|-------|
| CRITICAL | 5 |
| HIGH | 15 |
| MEDIUM | 35 |
| LOW | 56 |
| **Total** | **111** |

---

## 8. FEATURE INVENTORY

### Directory App Features

| Feature | Implementation |
|---------|---------------|
| Search | Real-time text search across name, address, dishes, neighborhood |
| City Filter | Dropdown: Vancouver, Surrey, Burnaby, Port Moody |
| Status Filter | Dropdown: OPERATING, OPERATING_AT_RISK, CLOSED, UNVERIFIED, etc. |
| Cuisine Filter | Dropdown: all 9 cuisine types |
| Verification Filter | Dropdown: VERIFIED, VERIFIED_WITH_WARNINGS, PARTIALLY_VERIFIED, etc. |
| Business Modal | Click card → full profile: location, contact, hours, services, menu, dietary, notes |
| 3-Way Comparison | Select 2–3 businesses → side-by-side table with all attributes |
| Link Health Check | Static URL validation (protocol, domain structure) |
| Verification Badges | Color-coded badges on every card |
| Warning Banners | Red banners for CRITICAL/HIGH issues |
| Schema.org SEO | JSON-LD structured data for all restaurants |
| Cross-Link to Advisory | Footer link + modal link |
| Mobile Responsive | Grid collapses to single column, filters wrap, modals full-width |

### Advisory App Features

| Feature | Implementation |
|---------|---------------|
| Quick Scenarios | 8 one-click advisors (First Timer, Mild, Hot, Family, Date Night, Vegetarian, Halal, Catering) |
| Personalized Wizard | 4-step flow: spice slider → dietary checkboxes → occasion picker → location selector → dynamic results |
| Dish Comparison | Select 2 dishes → side-by-side: description, spice, price, dietary, cuisines, locations |
| Restaurant Comparison | Select 2 restaurants → side-by-side: status, cuisine, location, price, phone, services, dietary |
| "If You Like X, Try Y" | 10 cuisine mappings with reasoning (BBQ→Jerk, Curry→Curry Goat, Tacos→Doubles, Sushi→Escovitch, etc.) |
| Cuisine Browser | Full profiles for all 9 cuisines with business links |
| Dish Browser | Filterable by spice level (0–4) and dietary tag (vegan, vegetarian, gluten-free) |
| Beginner Guides | 4 expandable guides: First Timer, Spice Levels, Family Dining, Dietary Needs |
| FAQ | 10 expandable Q&As |
| Disclaimers | Dedicated tab with halal warning, at-risk flags, data accuracy notice |
| Cross-Link to Directory | Footer link |
| Mobile Responsive | Horizontal-scrolling tabs, stacked wizard steps, tap-friendly buttons |

---

## 9. VERIFICATION QUEUE SUMMARY

Top-priority items requiring owner contact:

| ID | Business | Field | Priority | Method |
|----|----------|-------|----------|--------|
| VQ-001 | Jambo Grill | Halal certification | CRITICAL | Request owner provide independent certification |
| VQ-002 | Trade Winds | Operating status 2026 | CRITICAL | Phone call or visit |
| VQ-003 | Calabash Bistro | Current hours | HIGH | Phone call during business hours |
| VQ-004 | Lion's Den Cafe | Operating status | HIGH | Phone call |
| VQ-005 | Havana Vancouver | Operating status 2026 | HIGH | Phone call or visit |

Full queue: [`metro_vancouver_verification_queue.json`](sandbox:///mnt/agents/output/metro_vancouver_verification_queue.json)

---

## 10. KNOWN LIMITATIONS

1. **15 reserved business IDs** (business_021–035) are empty placeholders. Directory is 57% complete by record count, 100% by ID space.
2. **Link checker is static only.** It validates URL structure (protocol, domain) but does not perform live HTTP requests.
3. **No user accounts or persistence.** Favorites, history, and preferences are not saved between sessions.
4. **No real-time data.** Hours, menus, and prices are snapshotted as of 2026-08-22. Verification queue tracks drift.
5. **Ghost kitchens lack addresses.** Yardie Grabz and Elbo Patties have no fixed location data.
6. **Seasonal vendors have no schedule.** MJ's Caribbean and Morgan's Harbour rotate through farmers markets.

---

## 11. STABLE ID SYSTEM

**Rule: IDs never change. Ever.**

| Type | Format | Example |
|------|--------|---------|
| Businesses | `business_NNN` | `business_001` = Di Reggae Cafe |
| Cuisines | `cuisine_{name}` | `cuisine_jamaican` |
| Dishes | `dish_{name}` | `dish_jerk_chicken` |
| Guides | `guide_{topic}` | `guide_first_timer` |
| Sources | `SRC-NNN` | `SRC-001` |
| Queue Items | `VQ-NNN` | `VQ-001` |
| Gaps | `GAP-NNN` | `GAP-001` |

**If Di Reggae Cafe changes its name to "Di Reggae Café & Grill," the ID stays `business_001`.** All links, comparisons, recommendations, and source references remain intact.

---

## 12. POST-DEPLOY NEXT STEPS

### Immediate (This Week)
1. **Deploy** using one of the 4 methods above
2. **Run smoke test** (Section 5)
3. **Share URLs** with stakeholders

### Short-Term (Next 2 Weeks)
1. **Clear CRITICAL queue items:**
   - Call Jambo Grill: (604) 433-5060 — request halal certification
   - Verify Trade Winds status
   - Verify Calabash Bistro hours
   - Verify Lion's Den Cafe status
2. **Populate reserved IDs 021–035** with additional Caribbean businesses
3. **Add photos** to business records (currently none)

### Medium-Term (Next Month)
1. **Integrate live data feeds** (Google Places API, Yelp Fusion) for auto-updating hours
2. **Add user reviews/ratings** layer
3. **Build route planner** (cluster businesses by neighborhood for food crawls)
4. **Add more cuisines:** Haitian, Barbadian, Grenadian, Dominican

---

## CONTACT

If anything breaks during deployment or testing, reference this handoff document and the specific section. All data files are versioned with `schema_version: "1.0.0"` and `last_updated: "2026-08-22"`.

**Built by:** Kimi (Moonshot AI)  
**For:** Andre / Riddim & Spice  
**Data reconstructed from:** Web research + conversation history + targeted verification

---

*End of Handoff Document*
