# Health report 2026-12-08

**Map:** 1251 jobs (+4 vs last run), 9 new today.
**Run:** finding links 2.3 h.

**56 items need a look.**

### Link finder keeps failing (6)
_Links from the last good run are kept, but new jobs are missed until this is fixed._

- **Colorado State University Global** (161): 6 runs in a row — RuntimeError: icims: expected nested job-listing frame not found
- **Colgate University** (946): 2 runs in a row — RuntimeError: page status=403
- **Gettysburg College** (1154): 2 runs in a row — RuntimeError: Interfolio board 11803 returned no positions
- **University of Luxembourg** (1715): 2 runs in a row — RuntimeError: no jobs on the page (blocked?)
- **University of Bergen** (1724): 12 runs in a row — RuntimeError: no Jobbnorge postings on the positions page
- **Saint Francis University** (1840): 7 runs in a row — RuntimeError: page status=403

### Shrink guard held the old links (16)
_The board returned far fewer links than before._

- **Quinnipiac University** (184): board returned 0 links vs 17 before; old set kept
- **North Central College** (402): board returned 0 links vs 41 before; old set kept
- **University of Maryland Global Campus** (587): board returned 0 links vs 173 before; old set kept
- **Ferris State University** (633): board returned 30 links vs 219 before; old set kept
- **Dickinson State University** (821): board returned 42 links vs 353 before; old set kept
- **Felician University** (871): board returned 3 links vs 30 before; old set kept
- **SUNY-Delhi** (936): board returned 3 links vs 38 before; old set kept
- **Wittenberg University** (1067): board returned 0 links vs 18 before; old set kept
- **Cairn University-Langhorne** (1170): board returned 0 links vs 11 before; old set kept
- **University of Turku** (1673): board returned 0 links vs 12 before; old set kept
- **Université PSL** (1683): board returned 0 links vs 15 before; old set kept
- **University of Bologna** (1707): board returned 5 links vs 41 before; old set kept
- **University of Zurich** (1757): board returned 0 links vs 10 before; old set kept
- **University of New South Wales** (1789): board returned 0 links vs 96 before; old set kept
- **Deakin University** (1811): board returned 0 links vs 15 before; old set kept
- **The University of Hong Kong** (1846): board returned 30 links vs 527 before; old set kept

### Detail reader failed (2)

- **University of Tulsa** (1103): error — RuntimeError: oracle session capture failed: Page.goto: Timeout 25000ms exceeded. 
- **Champlain College** (1501): error — RuntimeError: oracle session capture failed: Timeout 15000ms exceeded while waiting for event "request" ======

### Jobs without details (3)

- **Simpson University** (117): 6 of 30 jobs have no details
- **North Central University** (679): 5 of 7 jobs have no details
- **Dickinson State University** (821): 303 of 353 jobs have no details

### Suspicious titles (19)
_Blank titles or site headings instead of job titles._

- **Arizona State University Campus Immersion** (63): 0 blank, 35 page-heading titles of 294
- **University of California-Berkeley** (74): 0 blank, 5 page-heading titles of 144
- **University of California-Riverside** (121): 0 blank, 24 page-heading titles of 104
- **San Jose State University** (141): 7 blank, 0 page-heading titles of 166
- **Stanford University** (153): 5 blank, 0 page-heading titles of 110
- **Cornell College** (348): 3 blank, 0 page-heading titles of 11
- **American International College** (571): 3 blank, 0 page-heading titles of 16
- **Johns Hopkins University** (590): 0 blank, 59 page-heading titles of 282
- **Paul Smiths College of Arts and Science** (985): 5 of 10 jobs titled “Careers - Paul Smith's College”
- **Rice University** (1394): 0 blank, 3 page-heading titles of 29
- **Randolph-Macon College** (1456): 0 blank, 3 page-heading titles of 17
- **Bethany College** (1566): 22 blank, 0 page-heading titles of 30
- **RWTH Aachen University** (1684): 5 of 8 jobs titled “This position is available on a part-time”
- **University of Milan** (1710): 23 of 24 jobs titled “Researcher (fixed-term): Public selections for fixed-term tenure track researche”
- **University of Adelaide** (1807): 9 of 10 jobs titled “Working with us | Adelaide University”
- **Ngee Ann Polytechnic** (1864): 8 of 8 jobs titled “Careers@Gov”
- **Temasek Polytechnic** (1867): 13 of 17 jobs titled “Careers@Gov”
- **Dundalk Institute of Technology** (1911): 4 blank, 0 page-heading titles of 6
- **Texas A & M University-Galveston** (1967): 8 of 11 jobs titled “Academic Professional Track (Non-Tenure): Open Rank & Title”

### Possibly in your fields but filtered out — new since last run (10)
_Faculty jobs mentioning a nearby field (analytics, data, IT, operations…). Reply with any that should be on the map._

- Assistant or Associate Professor in Marketing Analytics & AI - Nantes (position reference MKT27-ADIA) — Audencia Business School
- Assistant Professor Space Operations — Embry-Riddle Aeronautical University-Daytona Beach (Department of the College of Aviation)
- Postdoctoral Researcher in Economics - Artificial Intelligence and Labour Markets / Postdoktoral forskare i nationalekonomi - Artificiell intelligens och arbetsmarknader — Hanken School of Economics (School of Economics)
- Postdoctoral Research Associate - Smart Agriculture Systems and Data Analytics — Iowa State University
- Hourly Paid Lecturer - Sport Science-Data Visualisation — Nottingham Trent University (School of Science and Technology)
- Assistant Professor - Adjunct, CECH - School of Information Technology — University of Cincinnati-Main Campus (School of Information Technology)
- Postdoc position in cell fate decisions and tissue formation in zebrafish — University of Lausanne (Center for lntegrative Genomics)
- Postdoctoral Researcher in Machine Learning for Molecules and Materials — University of Luxembourg (Faculty of Science, Technology and Medicine)
- Lecturer/Teaching Assistant Professor (non tenure-track) — University of North Carolina-Charlotte (College of Computing & Informatics)
- Postdoc Researcher in Quantitative & Qualitative Symplectic Dynamics (f/m) — Université Grenoble Alpes
