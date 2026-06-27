# SEO Audit & Repair — Master Prompt
## Based on petcare.software implementation (March 2026)

Paste this entire prompt into a new Claude session to run the same analysis and repair process on a new site.

---

## CONTEXT FOR CLAUDE

You are helping repair and optimise a static Astro site for SEO. The site is built on Astro 5.x with Tailwind CSS, deployed to AWS Lightsail via GitHub Actions. Blog posts are stored as markdown files in `src/content/blog/`. The site uses a hub-and-spoke content cluster architecture.

We have previously executed this process on petcare.software and identified a repeatable set of failure patterns. Your job is to run the same diagnosis and repair on the site specified below.

**Server access:** `ssh lightsail` (Ubuntu 24.04)
**Deployment:** `rsync -avz --delete dist/ ubuntu@13.43.71.165:/var/www/{domain}/`
**SEO changelog tool:** `/Users/john/Projects-code/Front-end-sites/tools/gsc-client/src/enhanced-report.js`

---

## SITE TO AUDIT

**Domain:** [INSERT DOMAIN e.g. mydojo.software]
**Site folder:** [INSERT e.g. /Users/john/Projects-code/Front-end-sites/mydojo.software]
**Primary keywords:** [INSERT e.g. dojo management software, martial arts software]
**Target clusters:** [INSERT hub pages e.g. /dojo-software, /martial-arts-management]

---

## KNOWN FAILURE PATTERNS

These are the issues discovered on petcare.software. Check for all of them on the new site.

### Technical failures
- Sitemap not submitted to GSC, or submitted but showing 0 discovered pages
- `@astrojs/sitemap` installed but `site:` URL not set in `astro.config.mjs`
- `verify-seo.js` script missing from project `scripts/` directory (may exist at root level and need copying in)
- `/blog/tag/*` pages being generated without `noindex` — diluting topical authority
- `postbuild` hook pointing to wrong path for `verify-seo.js`
- Off-topic content in `src/content/blog/` confusing topical signals
- Screenshot image files referenced in HTML but not present in `public/images/`
- Sitemap XML files not being served correctly by Nginx (check `.xml` MIME type)

### Content failures
- Blog posts with 0 internal links (flat structure — no hub-and-spoke)
- Hub pages with no links to cluster posts
- Blog posts with informal "Related:" footer instead of `## Related Articles` section
- Hub link to pillar appearing after word 200 in body copy
- Related Articles section linking to wrong cluster (daycare links in boarding post etc.)
- Word counts well below the 1,200-word minimum for cluster posts
- Pillar pages below 1,800 words
- Pillar pages with fewer than 3 testimonials, fewer than 4 screenshots, no FAQ schema
- Homepage missing links to some pillar pages above the fold
- About page with no links to pillar pages and missing E-E-A-T signals
- Missing `author` field in frontmatter on some posts

---

## PHASE 1 — TECHNICAL FOUNDATION

### Step 1A: Run this audit first

```
Read the following files and confirm they exist:
- astro.config.mjs (confirm site: 'https://[domain]' is set and @astrojs/sitemap is installed)
- scripts/verify-seo.js (if missing, check if it exists at the root repo level ../scripts/verify-seo.js)
- package.json (confirm postbuild hook points to scripts/verify-seo.js, not ../scripts/verify-seo.js)
- public/robots.txt (confirm it references the sitemap URL)

Then run: npm run build
Report the full verify-seo.js output — total pages checked, errors, noindexed skipped.

Also report:
- Does /dist/sitemap-index.xml exist?
- How many URLs does it contain?
- Does it reference child sitemaps? If so, do they exist in /dist/?

Do not make any changes yet.
```

### Step 1B: Fix technical issues

If `verify-seo.js` is missing from the project scripts folder:
```
Copy verify-seo.js into this project:
mkdir -p scripts
cp ../scripts/verify-seo.js scripts/verify-seo.js

Update package.json postbuild hook to:
"postbuild": "node scripts/verify-seo.js"

Do not delete the original — it is shared by other sites.
```

If `/blog/tag/*` pages are being generated without noindex:
```
Find where /blog/tag/* pages are generated in the Astro project.
Either disable tag page generation entirely, or add noindex meta 
to the tag page layout. Confirm no /blog/tag/* URLs appear in 
/dist/sitemap-index.xml after rebuild.
```

**Gate:** Do not proceed to Phase 2 until `npm run build` passes with `verify-seo.js` showing 0 errors.

---

## PHASE 2 — CONTENT AUDIT

### Step 2A: Cluster structure audit

```
Read the site's main content structure and report:

1. What are the pillar/hub pages? (pages in src/pages/ that are 
   NOT blog posts — e.g. /dojo-software, /martial-arts-software)
   List each with its current word count (prose only, not component code).

2. For src/content/blog/, list ALL files with:
   - Filename
   - Estimated word count
   - Does it contain a link to any pillar page within the first 200 words? 
     (yes/no — list which pillar if yes)
   - Does it have a ## Related Articles section? (yes/no)
   - Has author field in frontmatter? (yes/no)
   - Is description under 160 characters? (yes/no, show char count)

Present as a table. Do not make any changes yet.
```

### Step 2B: Pillar page quality audit

```
For each pillar/hub page, check and report every item:

a. Prose word count (minimum required: 1,800)
b. Number of H2 sections (minimum: 6)
c. Named testimonials — how many? Are they real or [PLACEHOLDER]?
d. Case study block — present / placeholder / missing
e. Screenshots — how many slots? Do the image files actually exist in /public/?
f. CTA above the fold — yes/no
g. CTA at the bottom — yes/no
h. FAQ section — how many questions? (minimum: 5)
i. FAQ JSON-LD schema — check /dist/ built HTML for 
   <script type="application/ld+json"> containing "FAQPage"
j. Links to cluster posts (minimum: 3) — list them
k. Links to other pillar pages in body copy (minimum: 1)

Present as a table. Then list all failures prioritised by impact.
```

### Step 2C: Identify prohibited/off-topic content

```
Review all files in src/content/blog/ and identify any posts that:
- Are completely off-topic for the site's main subject matter
- Are tag archive pages (/blog/tag/*)
- Are stub pages under 300 words with no SEO value
- Are pages like /roadmap that have no search intent value

List them with a recommendation: DELETE or NOINDEX.
Do not make any changes yet.
```

---

## PHASE 3 — CLUSTER ARCHITECTURE

This is the hub-and-spoke model. Every blog post belongs to exactly one cluster. The pillar page is the hub. Blog posts are spokes. Both must link to each other.

### Step 3A: Define the cluster map

Before fixing anything, establish the cluster architecture for this site. Fill this in based on the site's subject matter:

```
[FILL IN BEFORE RUNNING]

Cluster 1 — Hub: /[hub-url]
Spokes: [list existing blog posts that belong here]
Missing spokes to create: [list target keywords not yet covered]

Cluster 2 — Hub: /[hub-url]
Spokes: [list existing blog posts]
Missing spokes to create: [list target keywords]

[repeat for each cluster]
```

### Step 3B: Cluster compliance audit

```
For each cluster defined above, audit every spoke post and report:

1. File exists in src/content/blog/? 
2. Hub link in first 200 words of body?
3. ## Related Articles section present with 3 links?
4. Word count vs minimum:
   - Migrated posts: 1,200+
   - Expanded posts: their stated target
   - Created posts: their stated target
5. In sitemap?

Present as a table per cluster.
```

---

## PHASE 4 — FIX EVERYTHING

Run fixes in this exact order. Each step builds on the previous.

### Fix order:

**1. Delete prohibited pages first** (reduces noise before other fixes)
**2. Fix technical issues** (sitemap, verify-seo.js, tag pages)
**3. Fix hub links in first 200 words** (all failing spoke posts)
**4. Fix/add Related Articles sections** (all spoke posts)
**5. Expand underweight posts** (posts below word count minimum)
**6. Fix pillar pages** (testimonials, screenshots, FAQ, CTAs)
**7. Fix homepage** (all pillar links above fold, trust signals)
**8. Fix About page** (E-E-A-T, pillar links)
**9. Create missing spoke posts** (new content for gap keywords)

### Fix prompt template for clusters:

```
Fix all issues in the [CLUSTER NAME] cluster in one pass.
Work through each step in order. Do not run the build until 
all steps are complete.

STEP 1 — Add hub links in first 200 words
For each file below, insert a contextual sentence linking to 
/[hub-url] immediately after the opening paragraph.
Use different anchor text in each file.
Files: [list files missing hub link]

STEP 2 — Fix/add Related Articles sections
For every post, remove informal footer links and replace with:

## Related Articles
- [Hub page title](/hub-url)
- [Post title](/blog/post-url)
- [Post title](/blog/post-url)

Specific links per post:
[file] → /hub-url + /blog/post-a + /blog/post-b
[repeat for each file]

STEP 3 — Expand underweight posts
[file] (~Xw → Y minimum)
Add sections: [describe new sections to add]

STEP 4 — Build and report
Run: npm run build
Report verify-seo.js in full. Fix any failures before finishing.
Report final word counts for all files.
```

---

## PHASE 5 — PILLAR PAGE STANDARD

Every pillar/hub page must meet this checklist before the project is complete:

| Check | Minimum | Notes |
|-------|---------|-------|
| Prose word count | 1,800+ | Competitors average 2,000–2,500 |
| H2 sections | 6+ | |
| Named testimonials | 3 | [PLACEHOLDER] acceptable until real ones available |
| Case study block | 1 | Business, problem, solution, metric |
| Screenshots | 4+ | Real product images — not broken references |
| CTA above fold | Required | Before first scroll |
| CTA at bottom | Required | |
| FAQ questions | 5–7 | |
| FAQ JSON-LD schema | Required | Check in built /dist/ HTML |
| Cluster spoke links | 3+ | In body or Related Articles |
| Other pillar links | 1+ | Cross-pillar body copy link |

### Pillar page structure template (10 sections, ~1,800 words):

1. H1 + hero (pain point + CTA) — 100 words
2. "Why [business type] management is harder than it should be" — 300 words, 4–5 pain points
3–6. "How [product] makes it simple" — 4 features × 150 words + screenshot each
7. Testimonials section — 150 words, 3 named testimonials
8. Case study block — 250 words, specific business/problem/solution/result
9. FAQ section — 300 words, 5–7 questions with FAQ JSON-LD schema
10. Final CTA + Related articles — 100 words, 3 links to cluster posts

### Testimonials guidance:

Real testimonials are strongly preferred. If collecting real ones, use [PLACEHOLDER] names clearly marked in source so they are easy to find and replace. If using placeholders, style them as "Early access customer — quote coming soon" rather than realistic-looking fake quotes.

### Screenshot guidance:

Real product screenshots are required. If not yet available:
- Create `src/components/ScreenshotPlaceholder.astro`
- Reference it with a descriptive caption
- Replace with real screenshots as soon as the product has real users

When real screenshots are available, copy them to `public/images/screenshots/` with clean filenames and reference with `<figure><img src="..." alt="..." loading="lazy"/><figcaption>...</figcaption></figure>`.

---

## PHASE 6 — HOMEPAGE AND ABOUT PAGE

### Homepage requirements:

```
Check src/pages/index.astro:
1. Word count (target: 800+)
2. Links to ALL pillar pages above the fold 
   (in hero section or immediately below it)
3. Trust signals present — founding story, credentials, 
   registration number, years of experience
4. No links to prohibited/low-value pages (/roadmap etc.)

Fix anything missing. Do not make any changes to working items.
```

### About page requirements:

```
Check src/pages/about.astro:
1. Word count (target: 1,400+)
2. E-E-A-T signals:
   - Founder's relevant professional background
   - Previous companies or products built in this space
   - Companies House / company registration number with link
   - Educational credentials if relevant
   - Personal connection to the problem being solved
3. Links to all pillar pages in an "Explore Our Platform" section
4. Organisation schema in <head>

Add an "Explore Our Platform" section near the bottom linking 
all pillar pages with descriptive anchor text.
```

---

## PHASE 7 — CONTENT QUALITY STANDARD

Every piece of content must meet these standards before being published:

**Cluster blog posts (minimum 1,200 words):**
- Contextual link to parent pillar within first 200 words of body
- `## Related Articles` section at bottom with 3 links (hub + 2 cluster posts)
- Title and description in frontmatter (description ≤160 chars)
- Author field in frontmatter
- Self-referencing canonical (handled by Astro layout — verify in built HTML)
- At least 2 inbound internal links from other published pages

**Quick-win new posts (targeting KD <30):**
- Research gap keywords competitors rank for that the site does not
- Target KD <30 for new site with low authority
- Create at 1,400+ words with FAQ schema and Related Articles

---

## PHASE 8 — STAGED LAUNCH PROTOCOL

Do not publish all content at once. Use this sequence:

**Sprint 1:** Pillar pages + homepage + about. Submit to GSC. Confirm all indexed before Sprint 2.

**Sprint 2:** Existing blog posts (migrated/expanded). Link from pillars first. Submit. Confirm indexed.

**Sprint 3:** New quick-win posts. Monitor GSC impressions weekly.

**Sprint 4:** Remaining content in batches of 5. Verify sitemap + ≥2 inbound links before each batch.

**Escalation triggers:**
- "Crawled — not indexed" on pillar page → expand word count, add social proof, strengthen E-E-A-T
- "Discovered — not indexed" → add more internal links, check sitemap
- Page indexed then de-indexed → run verify-seo.js immediately, check recent deployments
- 0 impressions after 14 days → re-run URL Inspection in GSC

---

## PHASE 9 — FINAL VALIDATION

Run this after all fixes are complete:

```
Run a comprehensive final audit across the entire site.

SECTION 1 — Technical
1. npm run build — report verify-seo.js output in full
2. astro.config.mjs — site URL set, sitemap configured, tag pages filtered
3. public/robots.txt — sitemap referenced
4. /dist/sitemap-index.xml — exists, URL count matches page count

SECTION 2 — Pillar pages
For each pillar page, report all 11 checklist items as a table.

SECTION 3 — Cluster completeness
For every cluster post across all clusters, report:
a. Exists b. Word count vs minimum c. Hub link <200w d. Related Articles e. In sitemap
Present as separate tables per cluster.

SECTION 4 — Cross-cluster linking
Each hub links to at least 1 other pillar in body copy — confirm.

SECTION 5 — Homepage and About
Homepage: word count, all pillar links above fold, trust signals
About: word count, E-E-A-T signals, all pillar links

SECTION 6 — Prohibited pages
Confirm none of these exist or are indexed:
- /blog/tag/* (noindex or absent)
- Any off-topic content identified in Phase 2C
- /roadmap or other low-value pages

SECTION 7 — Summary table
One row per section: Area | Status | Issues found
Then list every issue found, prioritised by impact.
```

---

## PHASE 10 — GSC SETUP CHECKLIST

After deployment, manually verify in Google Search Console:

1. **Sitemap** → Submit `https://[domain]/sitemap-index.xml`. Status should show "Success" with URL count matching local build. If "0 discovered pages" — the child sitemaps are likely inaccessible. Diagnose with `curl https://[domain]/sitemap-index.xml` and `curl https://[domain]/sitemap-0.xml`.

2. **Coverage report** → Check all 5 statuses:
   - Indexed: growing over time
   - Crawled — currently not indexed: investigate any pillar pages here
   - Discovered — currently not indexed: normal, resolves within 2 weeks
   - Not found (404): identify and either redirect or accept
   - Excluded by noindex: verify only tag pages and intentional exclusions

3. **URL Inspection** → Inspect each pillar page individually. Request indexing if not yet indexed. Check last crawl date and canonical.

4. **Core Web Vitals** → Will show "not enough data" on new sites. Run PageSpeed Insights manually on pillar pages instead.

5. **Manual Actions** → Must show "No issues detected". If not, fix before doing anything else.

6. **Search Analytics baseline** → Export current state (impressions, clicks, position for target keywords). This is your before-state for measuring progress.

---

## SEO CHANGELOG (Run after every batch of changes)

```bash
cd /Users/john/Projects-code/Front-end-sites/tools/gsc-client
node src/enhanced-report.js \
  --log-change="[What you changed]" \
  --sites=[domain] \
  --category=[content|technical|meta|links|schema|analytics|conversion|performance] \
  --reason="[Why you made the change]" \
  --expected-impact="[What metric should improve]" \
  --expected-timeline="[2-4 weeks]"
```

---

## MONITORING (Weekly, from Week 3 onwards)

Check GSC every Monday:
- Coverage report: any pillar pages moved from Indexed to non-indexed?
- Search analytics: impressions and average position for 10 target keywords
- Core Web Vitals: any new Poor ratings?
- Flag: any page with >14 days since submission and still 0 impressions

**First keyword impressions** for low-KD targets (KD <20) should appear within 3–4 weeks of indexing.

**First ranking movements** (positions 20–50) for primary keywords typically within 6–12 weeks, assuming content quality meets the competitor bar and domain has some existing trust signals.

---

## KEY LESSONS FROM petcare.software

1. **Sitemap is necessary but not sufficient.** Correct sitemap + broken internal linking = pages discovered but not indexed. Both must be fixed together.

2. **No page should go live with fewer than 2 inbound internal links.** This is enforced by `verify-seo.js`. It is the single most important structural rule.

3. **Hub-and-spoke linking must be bidirectional.** Hub links to spokes. Spokes link to hub in first 200 words. Missing either direction breaks topical authority signals.

4. **Related Articles sections must use `## heading` format.** Informal italic footers are not treated as structured content by crawlers.

5. **Off-topic content actively harms rankings.** 7 grooming posts on a kennel software site diluted topical signals across all clusters. Delete off-topic content before adding new content.

6. **Real screenshots matter for E-E-A-T.** Broken image references (404s) on pillar pages look like a non-functional product. Fix before any outreach.

7. **Placeholder testimonials are a trust risk.** Realistic-looking fake names and quotes can undermine credibility if anyone checks. Use clearly-marked placeholders or replace with "early adopter" CTA until real quotes are available.

8. **The About page is an E-E-A-T asset.** Founder credentials, previous relevant companies, registration numbers, and educational background directly support Google's quality assessment.

9. **Log every change.** The SEO changelog feeds the `/seo-check` report and creates an audit trail for diagnosing future ranking changes.

10. **Deploy and request indexing immediately after each sprint.** Google does not passively find new pages on low-traffic sites. Manual URL Inspection → Request Indexing is required for each new URL.