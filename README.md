# FG — Evidence-Based Natural Bodybuilding Coach (`v4`)

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-111827?logo=githubpages&logoColor=white)](https://ali-fg-coach.github.io/FG-evidence-based-personal-training/)
[![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?logo=html5&logoColor=white)](./index.html)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.4-FF6384?logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![Privacy](https://img.shields.io/badge/Privacy-100%25_LocalStorage-10a37f)](#architecture)

A zero-backend, RTL Persian **evidence-based natural hypertrophy, nutrition, and recovery web application** built as a single-file client-side app (`index.html`). Every training, nutrition, anthropometric, and supplement algorithm is anchored to peer-reviewed sports science literature (28+ PubMed / PMC / ISSN citations integrated directly inside the app's **Scientific References** tab).

> **Live Web App:** [https://ali-fg-coach.github.io/FG-evidence-based-personal-training/](https://ali-fg-coach.github.io/FG-evidence-based-personal-training/)

---

## Key Engineering & Sports-Science Features

1. **Dynamic Energy Balance & Adaptive TDEE (`Module 1`)**
   - Supports **Mifflin-St Jeor**, **Katch-McArdle**, and **Cunningham** BMR models.
   - Replaces static calorie deltas with experience- and body-fat-scaled percentage rates (`+6–12%` bulk; `-17–22%` cut; `-5%` recomp).
   - Computes a **7-day Exponential Moving Average (`α = 0.25`)** weight trend, **Observed Dynamic TDEE**, **NEAT step-floor alerts**, and **metabolic adaptation residual** checks.
2. **True Ingredient-Summed Meal & Iranian Market Cost Engine (`Module 2`)**
   - Uses a real nutrient database (`FOOD_DB`) so displayed meal calories, protein, carbs, fat, and fiber equal the exact arithmetic sum of ingredients.
   - Implements **FFM-scaled deficit protein** (`2.3–3.0 g/kg FFM`), a **hard dietary fat floor** (`max(0.5 g/kg, 20% kcal)`), scaled **dietary fiber** (`14 g / 1,000 kcal`, clamped `20–50 g`), **Diet Break (1–2 wk)** & **2-Day Carb Refeed** modes, and editable local market prices.
3. **Fractional Set Volume, Stretch-Mediated Selection & DDP Logger (`Module 3`)**
   - Counts weekly volume using **Pelland et al. (2025/2026)** fractional sets (`1.0×` primary + `0.5×` synergists) with a per-session volume cap warning (`>9.5` sets/muscle/session).
   - Prioritizes long-muscle-length exercises (*Seated Leg Curl*, *Overhead Cable Triceps Extension*, *Standing Calf Raise*, *Incline/Bayesian Curl*).
   - Per-set logging (`weight`, `reps`, `RIR`, `lengthened partial`) with **Dynamic Double Progression (DDP)** and an **Epley e1RM accuracy guard** restricted strictly to `≤ 10` reps.
4. **Sleep Science, Hooper Readiness Index & Reactive Deloads (`Module 4`)**
   - Tracks daily sleep hours (`<5h` acute MPS-reduction warning; 3-day rolling `<6h` compound-load warning) and the 4-item **Hooper Index (4–28)** with a 14-day rolling z-score baseline.
   - Includes a 1-tap **Active Deload** mode (`50%` sets, `RIR 3–4`) rather than complete training cessation.
5. **10-Point Anthropometrics, Confidence Bands & WHtR (`Module 5`)**
   - Tracks 10 circumferences (`wrist, arm, forearm, chest, shoulders, waist, hip, thigh, calf, neck`) with dated snapshots, **V-Taper ratio**, **Waist-to-Height Ratio (`WHtR`)**, and `±6%` / `±3.5%` uncertainty bands on Casey Butt & FFMI models.
6. **Tiered Supplements & Caffeine Sleep-Cutoff Calculator (`Module 6`)**
   - Auto-calculates weight-scaled creatine (`0.04 g/kg`) with a **14-day saturation weight-spike pause**.
   - Computes **Gardiner (2023)** caffeine bedtime cutoffs (`-8.8h` coffee / `-13.2h` pre-workout) and automatically switches late-evening lifters to a **Stim-Free** recommendation, while flagging refuted Tier F supplements (BCAAs, herbal T-boosters, glutamine).
7. **Clinical & Orthopedic Safety Guardrails (`Module 7` — 10 Presets + Custom Entry)**
   - **Acute Red-Flag Stop Gate:** Flags acute symptoms (renal colic, fever, hematuria, or post-op non-union recovery) with a prominent stop-training/supplement banner across all tabs.
   - **5 Metabolic & Medical Filters:** Auto-adjusts macros, meal ingredients, and supplement rules for **Kidney Stones** (`1.8 g/kg` protein ceiling, low-oxalate breakfast swap replacing peanut butter with olive oil/low-sodium dairy, `3.5–4L` hydration + citrate cue, creatine caution & high-dose Vitamin C warning), **Hypertension** (stim-free swap, `<1,500–2,000 mg` sodium, Valsalva breathing cue), **Insulin Resistance / Prediabetes** (`≥32 g` fiber floor, peri-workout carb timing), **GERD**, and **Anemia / Iron Deficiency**.
   - **5 Orthopedic & Physical Filters:** Automatically swaps high-risk movements inside the workout engine for **Lumbar Disc / Low Back** (axial-load swaps + McGill Big 3 cue), **Knee Pain / PFPS**, **Shoulder Impingement**, **Femoral Hardware / Prior Fracture** (radiographic-union clearance reminder, zero-impact/plyometric removal, controlled `10–15` rep `RIR 2–3` swaps), and **Wrist / Elbow Tendinopathy**.
   - **Custom Manual Limitations:** Users can add arbitrary custom medical or orthopedic notes that persist in `localStorage` and surface as live safety banners across Training, Nutrition, and Supplements.

---

## Architecture

- **Zero backend / 100% private:** All state persists locally in `localStorage` (`fitgenesis_v4`) with automatic schema migration from `fitgenesis_v3` and one-click JSON export/import.
- **PWA-ready:** Includes `manifest.json` so users can install the GitHub Pages URL directly to their Android/iOS home screen.

---

## Deploy on GitHub Pages (3 Steps)

1. Create a **Public** repository on GitHub (e.g., `fg-coach`).
2. Upload `index.html`, `README.md`, and `manifest.json` to the repository root (`main` branch).
3. Go to **Settings → Pages**, select **Deploy from a branch** → `main` / `/ (root)` → **Save**. Your live site will be online in ~60 seconds.

---

## Peer-Reviewed Scientific References

| Domain | Study | Link |
| :--- | :--- | :--- |
| Fractional Set Volume | Pelland et al. (2025/2026), *Sports Med.* 56(2):481–505 | [PubMed 41343037](https://pubmed.ncbi.nlm.nih.gov/41343037/) |
| Volume Dose-Response | Schoenfeld, Ogborn & Krieger (2017), *J Sports Sci.* | [PubMed 27433992](https://pubmed.ncbi.nlm.nih.gov/27433992/) |
| Optimal Weekly Sets (12–20) | Baz-Valle et al. (2022), *J Hum Kinet.* 81:199–210 | [PMC8884877](https://pmc.ncbi.nlm.nih.gov/articles/PMC8884877/) |
| Proximity to Failure (RIR) | Robinson et al. (2024), *Sports Med.* 54(9):2209–2231 | [PubMed 38970765](https://pubmed.ncbi.nlm.nih.gov/38970765/) |
| Failure vs. Non-Failure | Refalo et al. (2023), *Sports Med.* 53(3):649–665 | [PubMed 36334240](https://pubmed.ncbi.nlm.nih.gov/36334240/) |
| Seated vs. Prone Leg Curl | Maeo et al. (2021), *Med Sci Sports Exerc.* | [PMC7969179](https://pmc.ncbi.nlm.nih.gov/articles/PMC7969179/) |
| Overhead Triceps Extension | Maeo et al. (2023), *Eur J Sport Sci.* | [ResearchGate](https://www.researchgate.net/publication/361956092_Triceps_brachii_hypertrophy_is_substantially_greater_after_elbow_extension_training_performed_in_the_overhead_versus_neutral_arm_position) |
| Standing vs. Seated Calf | Kinoshita et al. (2023), *Front Physiol.* | [PMC10753835](https://pmc.ncbi.nlm.nih.gov/articles/PMC10753835/) |
| Lengthened Partials | Wolf et al. (2025), *PeerJ* 13:e18904 | [PubMed 39959841](https://pubmed.ncbi.nlm.nih.gov/39959841/) |
| Inter-Set Rest Intervals | Singer et al. (2024), *Front Sports Act Living* | [PubMed 39205815](https://pubmed.ncbi.nlm.nih.gov/39205815/) |
| Load vs. Rep Progression | Plotkin et al. (2022), *PeerJ* 10:e14142 | [PubMed 36199287](https://pubmed.ncbi.nlm.nih.gov/36199287/) |
| Active Deloading | Bell et al. (2023); Coleman et al. (2024), *PeerJ* | [PMC10809978](https://pmc.ncbi.nlm.nih.gov/articles/PMC10809978/) |
| Natural Contest Prep & Off-Season | Helms et al. (2014, 2023); Iraki et al. (2019) | [PMC4033492](https://pmc.ncbi.nlm.nih.gov/articles/PMC4033492/) / [PMC10620361](https://pmc.ncbi.nlm.nih.gov/articles/PMC10620361/) |
| Slow vs. Fast Cut / Bulk | Garthe et al. (2011, 2013) | [PubMed 21558571](https://pubmed.ncbi.nlm.nih.gov/21558571/) |
| Adaptive Thermogenesis | Hall et al. (2011); Trexler et al. (2014), *JISSN* | [PubMed 24571926](https://pubmed.ncbi.nlm.nih.gov/24571926/) |
| Protein Intake & 100g Bolus | Morton et al. (2018); Trommelen et al. (2023), *Cell Rep Med* | [PubMed 28698222](https://pubmed.ncbi.nlm.nih.gov/28698222/) / [PMC10772463](https://pmc.ncbi.nlm.nih.gov/articles/PMC10772463/) |
| Dietary Fat & Testosterone | Whittaker & Wu (2021), *J Steroid Biochem Mol Biol* | [PubMed 33741447](https://pubmed.ncbi.nlm.nih.gov/33741447/) |
| Diet Breaks & Refeeds | Peos et al. (2021 ICECAP); Siedler et al. (2023) | [PubMed 33587549](https://pubmed.ncbi.nlm.nih.gov/33587549/) / [PMC10170537](https://pmc.ncbi.nlm.nih.gov/articles/PMC10170537/) |
| Creatine & Caffeine Cutoff | Kreider et al. (2017, 2025); Gardiner et al. (2023) | [PMC11983583](https://pmc.ncbi.nlm.nih.gov/articles/PMC11983583/) / [PubMed 36870101](https://pubmed.ncbi.nlm.nih.gov/36870101/) |
| Omega-3 & Tier F Refutations | Jäger et al. (2025); Wolfe (2017); Clemesha (2020) | [PMC11737053](https://pmc.ncbi.nlm.nih.gov/articles/PMC11737053/) / [PMC5568273](https://pmc.ncbi.nlm.nih.gov/articles/PMC5568273/) |
| Sleep, MPS & Hooper Index | Lamon et al. (2021); Knowles et al. (2018); Hooper (1995) | [PMC7785053](https://pmc.ncbi.nlm.nih.gov/articles/PMC7785053/) / [PubMed 7898325](https://pubmed.ncbi.nlm.nih.gov/7898325/) |
| FFMI & WHtR | Kouri et al. (1995); *Frontiers in Nutrition* (2026) | [PubMed 7496846](https://pubmed.ncbi.nlm.nih.gov/7496846/) / [Frontiers 2026](https://www.frontiersin.org/journals/nutrition/articles/10.3389/fnut.2026.1768569/full) |

---

*Built by Ali — for educational and personal fitness tracking purposes; not medical advice.*
