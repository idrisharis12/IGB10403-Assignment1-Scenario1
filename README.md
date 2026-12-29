# IGB10403 Assignment 1 — Scenario 1: Reservoir Rainfall & Water Volume Monitoring

**Live Interactive Presentation:** https://idrisharis12.github.io/IGB10403-Assignment1-Scenario1/

- **Institution:** Universiti Kuala Lumpur — Malaysian Institute of Information Technology (UniKL MIIT)
- **Course:** IGB10403 Discrete Mathematics for IT (October 2026 Semester)
- **Lecturer:** Madam Norhatta Mohd
- **Course Leader:** Muhammad Fadil Zaidi
- **Class / Group:** Group 1 · Class L04 (T02)
- **Submission Deadline:** Friday, 1 January 2027 (11:59 PM)

## Team Members
1. **Muhammad Idris Haris Bin Ahmad Ritaudin** (`5222611105`) — *Team Lead*
2. **Syasya Syazwina Binti Mohd Zabidi** (`5222611156`)
3. **Roshazne Elia Binti Mohd Roshidi** (`5222610221`)
4. **Nureen Adilea Binti Mohd Zaini** (`5222610098`)

## Mathematical Summary (Scenario 1)
- **Derived Quadratic Model:** $V(x) = 0.075x^2 + 1.25x + 100$ (constant second difference $\Delta^2V = 15\text{ m}^3$; exact across all 13 Table 1 observations)
- **Empirical Domain & Range:** $D_{\text{obs}} = [10, 130]\text{ mm}$, $R_{\text{obs}} = [120, 1530]\text{ m}^3$
- **Safe Operational Domain & Range (700 m³ Cap):** $D_{\text{op}} = [0, x_{\max}] \approx [0, 81.50]\text{ mm}$ where $x_{\max} = \frac{-50+\sqrt{290500}}{6} \approx 81.4968\text{ mm}$, $R_{\text{op}} = [100, 700]\text{ m}^3$
- **Direct Proof:** $V(x_2) - V(x_1) = (x_2 - x_1)[0.075(x_2 + x_1) + 1.25] > 0$ on $[0, x_{\max}]$, proving strict monotonicity and $100 \le V(x) \le 700$
- **Predictions:** Interpolation $V(55) = 395.63\text{ m}^3$ (56.5% capacity, safe); Extrapolation $V(140) = 1,745.00\text{ m}^3$ (+1,045.00 m³ overflow)

## Repository Files
- [`index.html`](index.html) / [`IGB10403_Assignment1_Interactive_Slides.html`](IGB10403_Assignment1_Interactive_Slides.html) — Offline-ready 9-slide interactive hydrological telemetry presentation (GSAP 3.14.2 + live `0–140 mm` reservoir simulator)
- [`Assignment 1.pdf`](Assignment%201.pdf) — Original course assignment brief & rubric
- [`IGB10403_Assignment1_Scenario1_Report.pdf`](IGB10403_Assignment1_Scenario1_Report.pdf) / [`.docx`](IGB10403_Assignment1_Scenario1_Report.docx) — Full 5-page written report
- [`IGB10403_Assignment1_Scenario1_Slides.pdf`](IGB10403_Assignment1_Scenario1_Slides.pdf) / [`.pptx`](IGB10403_Assignment1_Scenario1_Slides.pptx) — 9-slide presentation deck with Scenario 1 visuals
- `reservoir_cover_hero.jpg`, `reservoir_catchment_scene.jpg`, `reservoir_spillway_overflow.jpg`, `gsap.min.js` — Local presentation assets
