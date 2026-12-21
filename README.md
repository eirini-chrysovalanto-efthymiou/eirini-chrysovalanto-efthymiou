# Eirini Chrysovalanto Efthymiou

**Physics undergraduate | Data analysis & medical physics**  
University of Ioannina, Greece

My main focus is data analysis: working with raw data, checking its quality, identifying meaningful patterns and presenting results through statistics and visualisations. Studying physics has given me a foundation in experimental measurements, mathematics and quantitative problem-solving. I am particularly interested in applying these skills to medical physics, imaging and research data.

## Technical skills

**Current focus**

```text
Python          ██████████  Data analysis
SQL             ██████████  Data analysis
Power BI        ██████████  Business intelligence
Tableau         ██████████  Data visualisation
Octave / MATLAB ██████░░░░  Scientific coursework
C               ███░░░░░░░  Programming fundamentals
matRad          ███░░░░░░░  Introductory training
```

*Bars indicate areas of focus, not measured coding hours or proficiency scores.*

**Data analysis:** pandas, NumPy, SciPy, Matplotlib, Plotly · SQLite, MySQL, joins, CTEs, window functions · Power Query, DAX, data modelling · Tableau calculated fields

**Scientific computing:** signal simulation, numerical methods, experimental data analysis, statistics and measurement quality · introductory treatment planning with matRad

**Data Science Professional, Workearly** — March 2024. Training in Python, SQL, ETL, data warehousing and business intelligence. I am continuing my SQL and Python training through Workearly.

## Medical physics

**Particle Therapy MasterClass — Thessaloniki, 23 March 2024**  
Certificate of participation, Aristotle University of Thessaloniki (AUTH) and GSI/CERN. I completed the online masterclass and its hands-on treatment-planning session using **matRad**.

Relevant university studies include Medical Physics and Radiation Physics, introductory dosimetry, radiation detectors, diagnostic imaging and experimental physics laboratories. My interests include quantitative medical image analysis and the reproducibility of measurements.

*Additional matRad material will be added to this portfolio when ready.*

## Selected data analysis projects

<table>
  <tr>
    <td width="190" height="190" align="center" valign="middle"><img src="assets/labscope-time-course.png" width="170" alt="LabScope — signal over time, mean ± SD of replicates"></td>
    <td valign="middle">
      <h3>LabScope</h3>
    <p><strong>From a messy instrument export to checked results in Python, SQL, Power BI and Tableau.</strong> 195 lab measurements (4 conditions plus blanks, 3 replicates, 12 hours) are cleaned with pandas and every decision is recorded. The data are stored in a SQLite star schema, analysed with SQL (CTEs, <code>RANK</code>, <code>LAG</code>) and compared against the control with Welch t-tests.</p>
    <p><strong>What it shows:</strong> Every planted data problem is caught. The duplicate row is removed. The empty cell, the detector saturation, the negative reading and the outlier stay in the table with a reason and are left out of the statistics. 191 of 195 points remain valid. Conditions A and C differ from the control (×1.50 and ×2.20, p &lt; 0.001). Condition B is 4.6 % higher but not significant (p = 0.16), so it is not reported as an effect. The pipeline stops if SQL and pandas disagree. The data are synthetic.</p>
    <p><a href="https://github.com/eirini-chrysovalanto-efthymiou/labscope">Project</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/labscope/blob/main/labscope/clean.py">Cleaning (pandas)</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/labscope/tree/main/sql">SQL analysis</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/labscope/blob/main/labscope/stats.py">Statistics</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/labscope/tree/main/bi">Power BI &amp; Tableau</a></p>
    </td>
  </tr>
  <tr>
    <td width="190" height="190" align="center" valign="middle"><img src="assets/signalscope-chart.svg" width="170" alt="SignalScope — average download speed and median latency across the 2.4 GHz and 5 GHz bands"></td>
    <td valign="middle">
      <h3>SignalScope</h3>
    <p><strong>From 72 Wi‑Fi measurements to an interactive dashboard.</strong> It validates CSV records in Python, stores them in SQLite, and compares connection quality across locations and frequency bands.</p>
    <p><strong>What the demo shows:</strong> Select 5 GHz and the dashboard updates from 72 samples to 36. It recalculates the charts and the average download speed (123.2 Mbps across all bands; 147.0 Mbps in the 5 GHz subset). The data are synthetic; these figures demonstrate the workflow, not real network performance.</p>
    <p><a href="https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/projects/signalscope">Project</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/projects/signalscope/signalscope/storage.py">Python import</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/projects/signalscope/signalscope/analysis.sql">SQL analysis</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/actions">Automated checks</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/projects/signalscope/THIRD_PARTY.md">Code credits</a></p>
    </td>
  </tr>
  <tr>
    <td width="190" height="190" align="center" valign="middle"><img src="assets/retail-bi-scorecard.svg" width="170" alt="Retail BI Scorecard — revenue, orders and average-order-value KPIs, revenue by month and revenue by category"></td>
    <td valign="middle">
      <h3>Retail BI Scorecard</h3>
    <p><strong>A tested ETL pipeline and star schema that turn synthetic sales into a decision-ready scorecard.</strong> Built in Python and SQLite, with revenue and orders KPIs cross-indexed by month and product category.</p>
    <p><a href="https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/bi-learning-path">BI foundations &amp; model</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/bi-learning-path/examples/model/retail-scorecard.svg">Scorecard model</a> · <a href="https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/python-learning-path">Python &amp; SQL analysis</a></p>
    </td>
  </tr>
</table>

## Data analysis

| Project | What you can review |
| --- | --- |
| [Python & retail-data analysis](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/python-learning-path) | Data preparation in NumPy and Pandas, charts in Matplotlib and Plotly, and an end-to-end case using synthetic sales data. |
| [SQL & retail analytics](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/sql-learning-path) | Joins, CTEs, window functions, and transactions. The [MySQL 8.4 check](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/sql-learning-path/mysql) compares 50 statements against the SQLite results. |
| [BI foundations](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/bi-learning-path) | A verified [retail sales scorecard](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/bi-learning-path/examples/model/retail-scorecard.svg), backed by a tested ETL pipeline and star schema. Includes Power Query, DAX, and Tableau study material. |

## Scientific programming & coursework

| Project | What you can review |
| --- | --- |
| [Telecommunications lab](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB) | GNU Octave examples for sampled signals, Gaussian noise, frequency–wavelength conversions, and link budgets. |
| [C fundamentals & numerical practice](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/c-learning-path) | Eight compiled examples on functions, arrays, pointers, structs, and files. |
| [Matrix operations with loops](https://github.com/eirini-chrysovalanto-efthymiou/Matlab-_matrix_with_loops) | Element-wise transformations, indexing, and extrema in GNU Octave. |
| [Euler form converter](https://github.com/eirini-chrysovalanto-efthymiou/euler-form-converter_Octave-) | Complex numbers, functions, and input validation in GNU Octave. |

The examples are educational. The project READMEs describe the datasets, checks, and any limitations.

## Additional application showcases

These are application projects alongside my main focus on data analysis. The linked showcases describe their functionality and technology; I do not present web development as my primary specialisation.

<table>
  <tr>
    <td width="190" height="190" align="center" valign="middle"><img src="assets/sky-app.png" width="170" alt="Sky app — maps &amp; city buses screen on mobile"></td>
    <td valign="middle">
      <h3>Sky — student companion</h3>
    <p><strong>Live:</strong> <a href="https://sky-foititiko.pages.dev/">sky-foititiko.pages.dev</a></p>
    <p>A student-life web app for the University of Ioannina that brings the timetable, campus maps &amp; city buses, notes and an exam-season plan into one mobile-first place. I worked on the design and testing; the standalone build and packaging are done in Python (with SymPy for symbolic maths), and it is hosted on Cloudflare Pages.</p>
    </td>
  </tr>
</table>

### Sky Works — Pastry Shop Operations

**Business management platform for everyday retail and production workflows.**

- Customer orders and deposits, inventory, product categories and price catalog.
- Team calendar, employee notes, staff scheduling and distinct employee/owner access.
- Business analytics and an SQL reporting workspace.

**Application stack:** React · TypeScript · Cloudflare Workers · Cloudflare D1 (SQL)

[View project showcase](https://github.com/eirini-chrysovalanto-efthymiou/sky-works-showcase)

### Shift Planner — Workforce Scheduling

**Interactive workforce scheduling tool for flexible date ranges and staff coverage.**

- Calendar-style shift assignments, staff lists, filtering, undo and batch editing.
- Coverage monitoring and scheduling checks, with PDF and CSV export in supported environments.

**Application stack:** HTML · CSS · JavaScript

[View project showcase](https://github.com/eirini-chrysovalanto-efthymiou/shift-planner-showcase)

*Both are development showcases. Source code, private application links and business or employee data remain private.*

## Languages

Greek (native) · English — Proficiency (C2)
