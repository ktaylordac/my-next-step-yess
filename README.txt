MY NEXT STEP – YESS — FINAL WORKING MASTER

11-page HTML student portal with shared styling.

Integrated:
- Kristen, YESS Counselor at Salt Lake Youth Services (DT)
- ktdacquisto@graniteschools.org
- 385-646-1790
- Monday–Friday, 8:00 AM–3:00 PM
- Josie, YESS Counselor at DSI/Gemstone and Westbrook Transition 1 Classroom
- jdoppelt@graniteschools.org
- 385-646-0105
- Lee, YESS Counselor at Decker Lake
- lmarchant@graniteschools.org
- 385-646-7135
- Allyson, SLVDC Registrar
- alesuma@graniteschools.org
- 385-646-2421
- Christy, DSI/Gemstone and Decker Lake Registrar
- cjanderson1@graniteschools.org
- 385-646-2087
- Westbrook Transition 1 registrar contact
- mnwilliams@graniteschools.org
- 385-646-2327
- Credit Tracker form: https://forms.gle/hP7GPwFDKoMyH3q1A
- YouScience form: https://forms.gle/7qF5J5j5Rv13oeM59
- YESS website
- Granite registration information
- Fee waiver, free/reduced meals, and McKinney-Vento resources
- Utah Adult Education, GED/HSE, and Focused Graduation Pathway links

Preview: open index.html.
Hosting: upload all .html files and style.css to GitHub Pages or another static host.

Added: Utah statewide school/district directory, charter-school directory, school comparison/report cards, and Utah regional education links.

Added: YESS DSI/Gemstone, YESS Decker Lake and SLVDC, Westbrook Transition classrooms, statewide secure-care/YIC sites, and Utah RTC education/directory information.

Added: Job Corps information and current Utah center search; DCFS/foster-care education, employment, TAL, ETV, scholarship, housing/transportation, and Youth-in-Care resources.

Statewide resource audit additions: Utah Dropout Prevention/Recovery, CTE, WIOA Youth, Vocational Rehabilitation, USHE colleges/technical colleges, Utah scholarships/aid, Admit Utah, 211 Utah, McKinney-Vento, Youth-in-Care, disability transition, and education-rights/dispute resources.

Added AGENTS.md for AI coding agents. Fixed counselor phone number typo (was 365-646-1790 on some pages, correct number is 385-646-1790, now consistent everywhere). Updated all 10 remaining pages' headers to the current logo-based branding used on index.html (previously only index.html had been updated).

Code quality pass: added a mobile hamburger menu (nav.js + style.css) since the nav bar previously disappeared with no replacement below 950px width; added rel="noopener" to all 46 external target="_blank" links; added favicon.png, meta descriptions, and Open Graph tags to all 11 pages; fixed the resource card QR image having no max-width (could overflow its card) and shrank the file from 1.1MB to ~420KB.

Restored style.css: an earlier commit ("Enhanced branding") had already dropped several component styles (.stat-card, .path-card, .flow, .quote-list, .contact-grid, .checklist, details/summary accordion), and the very next commit replaced most of the rest of the file with a stripped-down version — losing .card/.link-card box styling and the section container's padding/max-width (text was touching the window edges). Rebuilt style.css from the last known-complete version (git commit 5c9a442) plus the newer resource-card-grid styling the current HTML depends on (from 5dbb971), plus this session's mobile-nav-toggle CSS. Verified all page types render correctly (cards, link-cards, stat-cards, flow diagram, quote-list, accordion, resource cards, mobile menu) before and after in a browser.

Fixed expandable sections (details/summary, e.g. resources.html) having no padding around their content when open, and no bottom padding when closed. Raised the breakpoint where the header switches from a single-row nav to the hamburger menu from 950px to 1600px, since with 10 nav links + a CTA button there wasn't enough room on typical laptop-width screens (~1280-1440px) and individual link labels were wrapping onto two lines unevenly. Full single-row nav now only shows above 1600px viewport width, where it's guaranteed to fit on one line; everywhere else uses the hamburger dropdown.

Added a table-of-contents sidebar to resources.html (it has 12 sections and was long enough to warrant one). Sticky sidebar alongside the content above 900px width; collapses into an "On This Page" dropdown above that, reusing nav.js's toggle pattern. Added a heading + id to every linkable section, including a new "Quick Categories" heading on the previously-unlabeled first section.

Updated credits.html credit-tracker guidance to explain green, yellow, and red tracker colors for completed, enrolled/unfinished, and still-needed graduation credits.

Updated credits.html graduation requirements guidance and credit-path next steps.

Added YESS credit-tracker template examples and a generic Utah state graduation-requirements checklist to credits.html.

Updated credits.html quick-action cards so each one links to its matching section on the same page.

Updated the home-page message for YESS students returning to or continuing education, recovering credits, or planning what comes next. Renamed the Transition page and its sitewide navigation label to “Take My Next Step.”

Added expandable Salt Lake County and statewide resource directories for housing, food, UTA transportation, jobs, IDs, health, financial help, clothing, and education/foster-care transition supports, including DWS, Vocational Rehabilitation, TAL/ETV, ETCAs, and Check & Connect.

Updated the Records page with a visual Granite/non-Granite transcript-transfer diagram, follow-up and credit-review steps, and a reminder to request records from every school where credits were earned.

Updated Take My Next Step with boundary-school and Granite high-school guidance, treatment record steps, Utah secure-care/ETCA direction, alternative-program examples, a Weber Basin Job Corps link, and a counselor help button.

Updated the YouScience page with original-account login steps and YouScience Support contact information for former YESS students.

Updated the YouScience resume section with Resume Builder steps, the official YouScience guide, and Grammarly’s Resume Builder.

Adjusted the YouScience account callout so its guidance reads left to right beneath the question instead of in side-by-side panels.

Expanded My Future with Utah job-search and youth workforce help, paid-learning paths, career licenses and certifications, technical colleges, public two- and four-year college applications, private college options, and military/JROTC guidance.

Added a home-page IEP option and a new Utah post-high-school guide covering district transition programs, college, technical training, employment, independent living, and adult disability services, with details for Granite GTSA and Provo East Bay Post High.

Removed the home-page “Save This Resource” card and added site, email, and phone information for Kristen, Josie, and Lee to the home and Get Help pages.

Renamed the home-page adult education button to “Thinking about Adult Education.”

Updated the Know My Numbers page with an image preview and link for the current YESS credit tracker template, and removed the setup placeholder beside the private tracker request button.

Updated the Records and Transcripts transfer diagram to direct students to the YESS registrar contact information below it.
Updated the Records page with official transcript contacts for SLVDC, DSI/Gemstone, Westbrook Transition 1, and Decker Lake.

Added Meta’s America’s Workforce Academy to the Pay for My Future page, including application requirements and guidance for students with juvenile justice or other legal-system involvement.
Expanded Pay for My Future with FAFSA independent-student guidance for foster care and court wards, foster-youth scholarships and ETV/Pell Grant resources, Salt Lake-area apprenticeships, employer help, and local college financial aid offices.

Removed the duplicate Pay for My Future introduction and unlinked category cards, and moved Meta’s America’s Workforce Academy below the linked category buttons.
Fixed the bottom Resources callouts so their descriptions read left to right beneath each heading and “Ask for help” button, with both buttons linking to Get Help.

Corrected the Utah 24-credit graduation checklist to include Financial Literacy and 5.5 elective credits, and added Granite School District's full 27-credit diploma checklist to credits.html.

Added a YouTube production package with a timed website tour, education-focused narration, upload-ready captions, recording guidance, and YouTube title, description, chapters, tags, and thumbnail direction.


Audited every site link, confirmed all local pages and section links resolve, and replaced stale or tracking-based external URLs with stable canonical destinations.
Confirmed the cosmetology and barbering resource uses DOPL's current website instead of the retired commerce.utah.gov address.
Replaced the broken WIOA Youth page links with the Utah Department of Workforce Services location finder so students can ask a local office about WIOA support.

Replaced broken Today’s Military links on My Future with official USA.gov and Department of Defense resources for service branches, eligibility, recruiters, and JROTC.

Replaced the retired Granite School District PDC listing with Granite Education Foundation information for student and family basic-needs help, school support, donations, and volunteering.

Removed the outdated correction note from the Utah 24-credit diploma requirements card.

Replaced the inactive USA.gov “Compare branches” link on My Future with the Department of Defense’s Our Forces page.

Added an accessible home-page search that helps students find pages by topic, including credits, records, careers, housing, and support.

Added School Counseling Lessons to the homepage, sitewide menus, and search, beginning with Post-Secondary Education Options and related student resources.
