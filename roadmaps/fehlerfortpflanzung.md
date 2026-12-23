# Plan: Lerneinheit „Fehlerfortpflanzung“ (all experiments)

The implementation plan for a short unit on Gaussian error propagation, for all experiments, written so that a new session can pick it up. It belongs to no experiment, so it is not in the overview of `../roadmaps.md`.

Written 2026-12-23. No timeline.

**Status (2026-12-23): phases 1–3 and 6 built; the unit is live at `/fehler/`; its section on both landing pages is built (phase 5), released as beta. Still to do in phase 5: leave `fehler` out in `engagement.py`.** The unit is in `../../interapt-fehler-module/` (its `design_notes.md` lists what was decided while building). Next: O1 (section 10). One deviation: the Trägheitsmoment block names Gl. 2.8 without printing it, since that module's spoiler rule 3 (and a test) keeps the formula out.

**Why.** Student feedback named „Gaußsche Fehlerfortpflanzung“ as a difficulty and asked for an explanation in the modules. The script (chapter I) derives the general law (I.27) but spells out only two special cases, the sum (I.28) and the product (I.29). Most formulas students evaluate contain **powers** (T², d⁴), and the script gives no rule for them. The modules cover the topic in one place only: the zero ϑ₀ = −a/b in the gas module (W2 2/3).


## 0 Read first

1. `../roadmaps.md`: sections 7 (release) and 9 (rules for every module).
2. The script, chapter I (pp. 32–42), in `../../Other/physikpraktikum_bd1_2025-26.pdf`. The unit uses its words and symbols: **Fehler**, not „Unsicherheit“; σ_x; „Fehlerfortpflanzungsgesetz“.
3. `../../interapt-diffusion-module/design_notes.md`: the frame this unit is copied from (section 7).
4. `../design_notes.md`: login, designs, beta cards.


## 1 Settled (Carlo, 2026-12-23)

| What | Why |
|---|---|
| **A unit of its own at `/fehler/`**, with the shared login | One text to maintain, and students do it once, whichever modules they use. A chapter copied into each module would repeat itself and exist five times. |
| **Three ways in:** a link in the modules, a link in their glossaries, and a place of its own on the landing pages | Section 2. Pohl gets neither link; Präzession's wait until after t2. |
| **The link opens a new tab** | The crucial point for Carlo: the module stays open where the student left it. |
| **In the modules the link looks like the offer of an optional simulation** (`.optional-offer`) | Consistent look; students already know it as „optional“. |
| **On the landing pages a section of its own at the top; the experiments follow under their own headline** (replaces the line below the list) | It is not an experiment, and separate headlines say so. It reaches students who write their protocol or whose experiment has no module (e.g. Versuche 1 and 7). |
| **Pohl stays as it is** | It has no Messstrategie page and is built differently from the other modules anyway. Its students find the unit on the landing page. |
| **Headlines „Grundlagen“ and „Versuche“** | One word each. „Versuche“ rather than „Experimente“, since the cards („Versuch 3“), the script and the M page all say „Versuch“. |
| **Präzession gets its block, offer and glossary entry together, after the running cohort's t2 survey** | It is the only module under study that gets the link. The effect on the data is small (section 6), but the material would change between groups of one cohort. Until then its students find the unit on the landing page. Gas, Diffusion and Trägheitsmoment aren't part of the study and don't wait. |
| **No effort rating** | The unit is there to help students, not for the study. |
| **Optional everywhere** | No module requires it, waits for it or counts it. |


## 2 Access

### 2.1 In the modules: a block, then the offer

Each module except Pohl gets a short block **„Welche Größe bestimmt den Fehler?“** (section 4) and directly below it the offer:

```html
<div class="optional-offer">
    <p>Wie sich die Fehler der Messgrößen auf das Ergebnis übertragen, zeigt eine kurze Lerneinheit. Sie ist optional
       und öffnet sich in einem neuen Tab; diese Seite bleibt offen.</p>
    <button class="btn btn-quiet" (click)="openErrorUnit()">Zur Fehlerfortpflanzung →</button>
</div>
```

- **A `<button>`, not a link.** The existing CSS is written for `button.btn` in all five designs, so a button looks right without new rules.
- **`window.open(url, '_blank', 'noopener')`, called directly in the click handler**, so no pop-up blocker stops it. `noopener` also keeps the new tab from starting with a copy of the module's `sessionStorage` (dev mode, simulation gates).
- **The text says that a new tab opens**, since the button looks like those that stay in the tab.
- **The address** comes from one helper, the same file in every module: `new URL('../fehler/', document.baseURI)` on the server, `http://localhost:4206/` locally.
- **The block goes into the HTML report, the offer doesn't** (a way, not content: diffusion's rule for its virtual run).

| Module | Where | Note |
|---|---|---|
| Gas, Versuch 5 | end of `w4-measurement` (1/2) | |
| Gas, Versuch 6 | end of `k4-measurement` (1/2) | |
| Diffusion | end of `p5-measurement`, first page (4/5) | not the second page: it already ends with the offer of the virtual run |
| Präzession (after t2) | end of `p7-measurement` (3/4) „Weitere Fehlerquellen“ | the module has no `.optional-offer` yet: copy the rules from diffusion's `styles.css` (the block and its phone-width rule) |
| Trägheitsmoment | end of `p7-measurement` (1/2) | as Präzession: copy the rules |

### 2.2 In the glossaries

An entry **„Fehlerfortpflanzung“** in every module except Pohl (Präzession after t2): the law, the power rule, one sentence on when it holds, and the link to the unit.

- Here it is a normal `<a target="_blank" rel="noopener">`, since it stands in running text. Its `href` comes from the helper above, not from a fixed string, or it fails locally.
- The rule „no glossary links inside entries“ stays intact: this is not a `data-glossary` link.
- In the gas module, the word „Fehlerfortpflanzung“ on W2 (2/3) becomes a glossary link.

### 2.3 On the landing pages

Two sections with a headline each, the unit first:

| | Headline | Content |
|---|---|---|
| 1 | „Grundlagen“ | one card: „Fehlerfortpflanzung“ |
| 2 | „Versuche“ | the experiments' cards, as now |

- **The unit's card is compact:** title and one sentence, clearly lower than the experiments' cards, so that the first experiment is still visible without scrolling. Most students come for their experiment.
- **`index.html`** (CVC, Classic, Barbie, Vibe): the headline „Lernmodule“ becomes these two. The card is a normal `a.module-card` with `data-module="fehler"`, so the login script handles it without a change; the compact form is one extra class.
- **`index-m.html`**: the section goes above `.listenkopf`, outside the Praktikum filter, so it shows for both Praktika and isn't counted in „8 Versuche“. The list there already has a headline of its own (the Praktikum's name), which stays. The link needs `data-modul="fehler"` and the class `modul-link`, so that the login script rewrites its address.
- Not logged in, it leads through `login/?next=fehler`, like every card. It opens in the same tab: there is no work in progress to keep open.
- **Built 2026-12-23, as beta**, in both files. On `index.html` the card's classes are `basics beta`, on `index-m.html` the section is `.grundlagen`.
- **The colour** (Carlo, 2026-12-23): grey stands for „Grundlagen“, in beta and after (class `basics`). Versuche are light blue. A beta of either kind has a dashed top edge (class `beta`) and „(Beta)“ after the title. M has no such colours: its section and the button say the same.

### 2.4 Who arrives how

- **Logged in:** the cookie covers all modules, so the unit knows the student and their earlier answers.
- **Guest in the module:** guest in the unit too. Progress stays in that browser, as in every module.
- **Coming back later:** all pages are open from the start (section 3), so the unit also works for looking something up.


## 3 The unit

Goal: the student can take a formula from their own Auswertung, decide which σ to put in for each quantity, calculate σ_f, and say which quantity dominates it.

Linear, four pages, no strands, no tests, no Abschluss. **Every page is open in the nav from the start**, unlike in the modules: students come back for one formula. The start page lists the four pages with one sentence each.

| # | Route | Page | Simulation |
|---|---|---|---|
| 1 | `f1-sigma` | Welches σ setze ich ein? | — (a figure) |
| 2 | `f2-slope` | Eine Messgröße: Auf die Steigung kommt es an | `sim-slope` |
| 3 | `f3-several` | Mehrere Messgrößen: Warum quadratisch? | `sim-scatter` |
| 4 | `f4-powers` | Potenzen, Beispiel und Fallen | `sim-budget` |

### Page 1: Welches σ setze ich ein?

- σ_x in the law is the error of **the value you put into the formula**. If that is a mean, it is s/√n (I.6), not s (I.5).
- Where it comes from: repeated measurement; the instrument (I.4, the stopwatch rule); a regression (σ_m, σ_b: I.13, I.14 or section I.7.2). Statistical and systematic errors combine quadratically (I.8).
- Many oscillations at once: T = t/N gives σ_T = σ_t/N.
- Questions: s or s/√n for a mean of ten values; the error of one period from ten.

### Page 2: Eine Messgröße

- `sim-slope`: a curve f(x) with x̄ and an interval ±σ_x on the x axis, carried over the tangent to an interval on the f axis. A steep curve stretches the error, a flat one shrinks it: σ_f = |f′(x̄)| σ_x.
- **Prediction before the simulation:** the same σ_x at a flat and at a steep point of x². Where is σ_f larger?
- The curve and the tangent part for a large σ_x: the law is a linear approximation (the script's Taylor expansion, I.34) and holds for small errors.
- Question: σ of ln x is σ_x/x (needed for the logarithmic decrement in Versuch 3, which has no block of its own).

### Page 3: Mehrere Messgrößen

- **Prediction:** a rectangle, the script's own example, with x = 20.0 ± 0.1 cm and y = 10.0 ± 0.1 cm. Do the two contributions to σ_A simply add up?
- `sim-scatter`: draws many pairs (x, y) and builds the histogram of f. Its width is compared with the plain sum (3.0 cm²) and the quadratic sum (2.24 cm²). The histogram agrees with the quadratic one, because both quantities are rarely off in the same direction at once.
- Then the law (I.27), read term by term: „Steigung mal Fehler, für jede Größe, quadratisch addiert“. The sum (I.28) and the product (I.29) follow.
- The condition: x and y are independent.

### Page 4: Potenzen, Beispiel und Fallen

- **The power rule**, missing in the script, derived from I.27 in two lines. For f = C·xᵃ·yᵇ:
  (σ_f/f)² = (a·σ_x/x)² + (b·σ_y/y)². The exponent multiplies the relative error, its sign doesn't matter, and exact constants drop out.
- **Worked example**, not taken from any experiment's Auswertung: g = 4π²ℓ/T² with ℓ = 1.000 ± 0.005 m and T = 2.01 ± 0.02 s. The contributions are 0.5 % and 2.0 %, together 2.1 %, so g = 9.8 ± 0.2 m/s².
- `sim-budget`: the two contributions as bars, with both errors as sliders. **Prediction:** which one is worth halving? Halving σ_ℓ leaves 2.0 %, halving σ_T gives 1.1 %. This is the link to the experiment: *measure carefully what dominates the error.*
- **Fallen**, each as a question:
  1. **T² is not T₁·T₂.** The same measured value counts fully twice: 2σ_T/T, not √2·σ_T/T.
  2. **The power rule fails for sums and differences, and when a quantity appears twice.** For f = x/(x − y) with x = 10.0 ± 0.1 and y = 3.0 ± 0.1, the full law gives 0.021. Treating numerator and denominator as independent gives 0.032, half as much again.
  3. **A shared error doesn't average out.** If every single result uses the same d, the error of d stays in the mean, however many measurements are taken. Average with the independent errors only, and add the shared one afterwards.
  4. **Rounding:** result and error at the same decimal place (script, section I.3).
- **„Auf einen Blick“** closes the page: σ of a mean, the law, sum, product, power, and the four Fallen in one line each. This is what students come back for.
- Last sentence: if they came from a module, it is still open in the other tab.

All numbers above were checked against a Monte Carlo run (2026-12-23).

**Left out:** the t-factor (the script's 1σ rule is enough here), correlated errors beyond the warning, how regression and the weighted mean work (the gas module has glossary terms for both).

Size: 4 pages, 10–12 retryable questions (choice and number questions), 3 simulations.


## 4 The blocks in the modules

Each block is about one formula of the experiment: which quantity dominates, and what that means for measuring. Three to six sentences and the formula, **no tracked question** in the first version, so the modules' totals, summaries and question IDs stay as they are. Formulas in the script's notation, no lab data and no typical lab errors.

| Module | Formula | What the block says |
|---|---|---|
| Gas, Versuch 6 | κ = 64 m_eff V/(T² p d⁴) (6.15) | d counts fourfold, T twice; m_eff, V and p once. So d deserves the care, and T gets better with many oscillations. **All κ values share d, V and m_eff** (Falle 3). |
| | κ = Δh₁/(Δh₁ − Δh₂) (6.16) | Δh₁ appears twice, so the full law (Falle 2): σ_κ² = [(Δh₂ σ_Δh₁)² + (Δh₁ σ_Δh₂)²]/(Δh₁ − Δh₂)⁴. |
| Gas, Versuch 5 | ΔQ = ½CU², Gl. 5.3 | U counts twice in ΔQ. In 5.3, Δp stands in the numerator (through ΔV) and in the denominator: the full law. ϑ₀ is already on W2. |
| Trägheitsmoment | Θ = D* T²/(4π²) | T counts twice, so many oscillations pay off. D* is shared by all bodies: it shifts them together and doesn't affect their ratios. |
| | Θ = T² g z m/(4π²) − m z² (2.8) | A difference with m and z in both terms: the full law. |
| Präzession | I = m_z g r/(ω_P ω_R) | Every quantity counts once, so the one with the largest relative error decides. From the regression of ω_P against 1/ω_R: the errors of the slope and of r. |
| Diffusion | D = s/(4y²), s the slope of x²(t) | y counts twice (the argument of erf; the script calls it u). For the points, σ(x²) = 2x·σ_x: their errors grow with x, so weight the regression (I.7.2). No value of y for c₀/16 or c₀/32 (diffusion's spoiler rules). |

**To correct along the way:** the gas module's K2 (2/3) teaches the weighted mean over all κ values with the error 1/√(Σ 1/σᵢ²). That holds only if σᵢ contains the independent errors, not the shared d. Add one sentence there.

**Modules built later** (Magnetfelder and others) get the block, the offer and the glossary entry from the start (roadmap, section 9).


## 5 Simulations

Canvas, no Unity. One small component with three presets, drawn on a model of pure functions with its own tests (diffusion's pattern).

| Preset | Target | Controls (at most three) |
|---|---|---|
| `sim-slope` | σ_f = slope × σ_x; the linear approximation | x̄, σ_x, function (x², √x, 1/x, ln x) |
| `sim-scatter` | quadratic, not plain sum | σ_x, σ_y, „Neu würfeln“ |
| `sim-budget` | the dominating contribution | σ_ℓ/ℓ, σ_T/T |

- **`sim-scatter` draws with a seeded generator**, so tests and screenshots repeat. Enough draws (about 10 000) that the histogram's width is within about 1 % of the law and visibly not the plain sum.
- **Colours** (roadmap, section 9): x uni-blau-2, y uni-blau-3, the result jura-rot, the same on every page, figure and slider. Bars and lines carry labels, so colour is never the only cue.
- **Model tests:** the law against numerical derivatives and against the drawn samples; the power rule against the law; the numbers of section 3.
- **Screenshots** in all five designs, CVC dark, and at phone width.


## 6 Tracking, and what it means for the running study

The study compares Pohl and Präzession with the Praktikumsbuch (surveys t1 until 2027-02-04, t2 after the protocols; `../../Other/INTERAPT_dates.md`). Checked on 2026-12-23 against `api/schema.sql`, `api/export.php` and the analysis project (`helpers/load.py`, `helpers/engagement.py`).

**The unit itself**

- It uses the existing channels (page visits, question attempts, marks, glossary views) under `module_id` `fehler`. **No change to the schema, the export or the loader:** it is one more row in `modules`.
- `engagement.py` scores every module it finds, so the unit would appear as a module with its own ICAP profile and panel. Leave `fehler` out there (one filter). The other modules' scores don't change, since everything is computed per module.
- The visits are worth keeping although the unit isn't part of the study: students working with the Praktikumsbuch can use it too, and t2 comes after the protocols. The visits show who did.

**A block and a link on an existing Messstrategie page**

| | Effect |
|---|---|
| Database format, export, loader | none |
| Number of units, share of pages with a question | none, as long as the block has **no page of its own and no question** |
| Active share (A) | a „Wichtig“ mark in the block counts, as anywhere on the page |
| Reading time (`reading_min`) | longer for students who open the unit: the module's page keeps counting in the background, up to the cap of 30 min per visit |

**A page of its own would be different:** it adds a unit to everyone's score, and the sub-pages after it move up, so `p7-measurement` page 4 would mean one page before the change and another after it. Hence a block, not a page.

**A glossary entry** affects the score slightly more than the block: looking up a term for 2 s or longer counts as active. Holding back only the block in a module under study would therefore gain nothing; both come together, after t2.

**In the analysis:** for page times, subtract the unit's visits by the same student. Note the date on which each module got its link.


## 7 Infrastructure

### 7.1 New repository

- `interapt-fehler-module`, a copy of the **diffusion module's files** (it has `LearningPage`, `QuestionBlock`, the number question and a canvas simulation).
- **Strip:** all diffusion content, `diffusion-sim`, the virtual run and `run-table`, the summary's target page and the way to the HTML report, the effort units.
- **Change:**
  - `MODULE_NAME = 'fehler'`, `STORAGE_PREFIX = 'fehler:'` (stored in the database, never changed later);
  - title „Fehlerfortpflanzung“, footer title, base href `/fehler/`, `.htaccess`, deploy path;
  - the `ng serve` port **4206** (4204 is reserved for magnetism, 4205 is gas);
  - the nav: every page open from the start.
- **`loginUrl()` in `session.ts` compares with port 4200 in every module**, so logging in from inside a module works locally only in Pohl. Compare with `localhost` in the new copy, and carry the fix over to the others.
- `README.md` and `design_notes.md` from day one; the latter takes over section 1 of this plan.
- One more copy of the shared files to keep in sync: add it to the list in Pohl's `design_notes.md`, section 8.

### 7.2 Portal

- `login/index.html`, `MODULES`: `fehler: { title: 'Fehlerfortpflanzung', devPort: 4206 }`.
- `api/config.php`, `modules`: `'fehler'`, locally from the start, on the server when tracking is tested.
- At release: the section on both landing pages (section 2.3), and the noscript text in `index-m.html`.

### 7.3 Order of deployment

**The unit goes live before any module links to it.** Otherwise the button opens an error page. Then the landing pages and the modules, in any order.


## 8 Work plan

| Phase | Work | Done when |
|---|---|---|
| 1 Scaffold | section 7.1 and the login entry; four empty pages | runs at :4206 through `login/?next=fehler`, with tracking against the local database |
| 2 Simulations | the model with its tests, the three presets | Carlo reviews screenshots |
| 3 Content | texts, questions, the figure on page 1, „Auf einen Blick“ | Carlo reviews texts and questions |
| 4 Hidden deploy | `/fehler/` without its section on the landing pages; tracking tested on the server | tutors' feedback in |
| 5 Landing pages | section 2.3 on both; `fehler` left out in `engagement.py` | screenshots in all five designs; this is the release |
| 6 Gas, Diffusion, Trägheitsmoment | block, offer, glossary entry; the sentence on K2; report registries regenerated | the way there and back tested in each, logged in and as a guest |
| 7 Präzession | the same | after the running cohort's t2 |


## 9 Done when

- From every module with the link, the button opens the unit in a new tab, and the module's page is unchanged in the old one, also on phones and in all five designs.
- A student logged in for the module is logged in in the unit; answers given there show again when coming from another module.
- Someone who hasn't seen the unit can calculate σ_κ from Gl. 6.15 after it, and say why d matters most.


## 10 Open

It doesn't block phases 1 and 2.

- **O1 What the GdE course teaches.** Students meet error calculation there first. Compare its notation and rules with the unit before phase 3 ends.

Settled 2026-12-23: access, headlines, Präzession's date, no link in Pohl, no effort rating (section 1). The feedback named no concrete difficulty, so the questions are spread evenly over the four pages.
