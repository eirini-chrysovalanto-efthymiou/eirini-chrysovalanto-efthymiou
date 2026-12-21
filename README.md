![Eirini Chrysovalanto Efthymiou — Physics, Data and Software](assets/profile-banner.svg)

<p align="center">
  <a href="#featured-project-labscope"><b>Featured projects</b></a> ·
  <a href="#data-analysis"><b>Data analysis</b></a> ·
  <a href="#scientific-programming--coursework"><b>Scientific programming</b></a> ·
  <a href="#applied-software-projects--showcases"><b>Applied software</b></a>
</p>

## About me

**Physics undergraduate · University of Ioannina**  
Scientific programming and data analysis with Python, SQL, Power BI, and C.

I use programming to explore physical systems and to turn raw data into results I can check and explain. My portfolio combines university lab work with applied practice and a shipped product. I earned Workearly's **Data Science Professional** certification in March 2024 and am continuing training in SQL and Python.

## Technical toolkit

| 🧮 Scientific computing & programming | 📊 Data analytics & business intelligence |
| :--- | :--- |
| **Python** · NumPy, SciPy, Pandas | **SQL** · SQLite, MySQL |
| **C** · arrays, pointers, structs, files | **Power BI** · Power Query, DAX |
| **GNU Octave / MATLAB** · numerical methods, sampled signals, complex numbers | **Tableau** · calculated fields and dashboards |
| [Scientific programming examples](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB) | [LabScope analytics workflow](https://github.com/eirini-chrysovalanto-efthymiou/labscope) |

| 🛠️ Applied software technologies | 🔬 How I approach a project |
| :--- | :--- |
| **HTML · CSS · JavaScript** | Clean and validate raw data |
| **React · TypeScript** (Sky Works showcase stack) | Model structured data and write reproducible queries |
| **Cloudflare Workers · D1** (Sky Works showcase stack) | Check numerical results, test assumptions and document limitations |
| [Shift Planner](https://github.com/eirini-chrysovalanto-efthymiou/shift-planner-showcase) · [Sky Works](https://github.com/eirini-chrysovalanto-efthymiou/sky-works-showcase) | [LabScope data quality](https://github.com/eirini-chrysovalanto-efthymiou/labscope/tree/main/sql) |

<details>
<summary><b>Explore the technical work</b> — click to expand</summary>

- **Python:** [NumPy/Pandas exercises and retail data analysis](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/python-learning-path), [LabScope cleaning and statistics](https://github.com/eirini-chrysovalanto-efthymiou/labscope/tree/main/labscope).
- **SQL:** [Joins, CTEs, window functions and MySQL verification](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/sql-learning-path).
- **BI:** [Retail scorecard and model design](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/bi-learning-path), [LabScope DAX/Tableau measures and reference values](https://github.com/eirini-chrysovalanto-efthymiou/labscope/tree/main/bi).
- **Scientific programming:** [Octave matrix operations](https://github.com/eirini-chrysovalanto-efthymiou/Matlab-_matrix_with_loops), [Euler form converter](https://github.com/eirini-chrysovalanto-efthymiou/euler-form-converter_Octave-), [C examples](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/c-learning-path).

</details>

## Portfolio at a glance

| Project | Demonstrated work |
| :--- | :--- |
| [**LabScope**](#featured-project-labscope) | Synthetic lab instrument data, quality flags, SQL star schema, statistical analysis |
| [**SignalScope**](#featured-project-signalscope) | Synthetic Wi-Fi measurements, validated imports and interactive dashboard |
| [**Retail BI Scorecard**](#featured-project-retail-bi-scorecard) | Synthetic retail ETL, verified SQL metrics and scorecard |
| [**Sky — student companion**](#shipped-product-sky--student-companion) | Responsive student-life app; design and testing |
| [**Sky Works and Shift Planner**](#applied-software-projects--showcases) | Business operations and workforce scheduling showcases; private implementation |

## Featured project: LabScope

**From a messy instrument export to checked results in Python, SQL, Power BI and Tableau.** 195 lab measurements (4 conditions plus blanks, 3 replicates, 12 hours) are cleaned with pandas and every decision is recorded. The data are stored in a SQLite star schema, analysed with SQL (CTEs, `RANK`, `LAG`) and compared against the control with Welch t-tests.

![LabScope — signal over time, mean ± SD of replicates](assets/labscope-time-course.png)

**What it shows:** Every planted data problem is caught. The duplicate row is removed. The empty cell, the detector saturation, the negative reading and the outlier stay in the table with a reason and are left out of the statistics. 191 of 195 points remain valid. Conditions A and C differ from the control (×1.50 and ×2.20, p < 0.001). Condition B is 4.6 % higher but not significant (p = 0.16), so it is not reported as an effect. The pipeline stops if SQL and pandas disagree. The data are synthetic.

[Project](https://github.com/eirini-chrysovalanto-efthymiou/labscope) · [Cleaning (pandas)](https://github.com/eirini-chrysovalanto-efthymiou/labscope/blob/main/labscope/clean.py) · [SQL analysis](https://github.com/eirini-chrysovalanto-efthymiou/labscope/tree/main/sql) · [Statistics](https://github.com/eirini-chrysovalanto-efthymiou/labscope/blob/main/labscope/stats.py) · [Power BI & Tableau](https://github.com/eirini-chrysovalanto-efthymiou/labscope/tree/main/bi)

## Featured project: SignalScope

**From 72 Wi‑Fi measurements to an interactive dashboard.** It validates CSV records in Python, stores them in SQLite, and compares connection quality across locations and frequency bands.

![SignalScope — average download speed and median latency across the 2.4 GHz and 5 GHz bands](assets/signalscope-chart.svg)

**What the demo shows:** Select 5 GHz and the dashboard updates from 72 samples to 36. It recalculates the charts and the average download speed (123.2 Mbps across all bands; 147.0 Mbps in the 5 GHz subset). The data are synthetic; these figures demonstrate the workflow, not real network performance.

[Project](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/projects/signalscope) · [Python import](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/projects/signalscope/signalscope/storage.py) · [SQL analysis](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/projects/signalscope/signalscope/analysis.sql) · [Automated checks](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/actions) · [Code credits](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/projects/signalscope/THIRD_PARTY.md)

## Featured project: Retail BI Scorecard

**A tested ETL pipeline and star schema that turn synthetic sales into a decision-ready scorecard.** Built in Python and SQLite, with revenue and orders KPIs cross-indexed by month and product category.

![Retail BI Scorecard — revenue, orders and average-order-value KPIs, revenue by month and revenue by category](assets/retail-bi-scorecard.svg)

[BI foundations & model](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/bi-learning-path) · [Scorecard model](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/blob/main/bi-learning-path/examples/model/retail-scorecard.svg) · [Python & SQL analysis](https://github.com/eirini-chrysovalanto-efthymiou/TELECOM__fundamentals_MATLAB/tree/main/python-learning-path)

## Shipped product: Sky — student companion

**Live:** [sky-foititiko.pages.dev](https://sky-foititiko.pages.dev/)

A student-life web app for the University of Ioannina that brings the timetable, campus maps & city buses, notes and an exam-season plan into one mobile-first place. I worked on the design and testing; the standalone build and packaging are done in Python (with SymPy for symbolic maths), and it is hosted on Cloudflare Pages. Privacy-first — end-to-end encrypted notes and no selling of data.

![Sky app — maps & city buses screen on mobile](assets/sky-app.png)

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

## Applied software projects — showcases

### Sky Works — Pastry Shop Operations

**Business management platform for everyday retail and production workflows.**

- Customer orders and deposits, inventory, product categories and price catalog.
- Team calendar, employee notes, staff scheduling and distinct employee/owner access.
- Business analytics and an SQL reporting workspace.

**Technology:** React · TypeScript · Cloudflare Workers · Cloudflare D1 (SQL)

[View project showcase](https://github.com/eirini-chrysovalanto-efthymiou/sky-works-showcase)

### Shift Planner — Workforce Scheduling

**Interactive workforce scheduling tool for flexible date ranges and staff coverage.**

- Calendar-style shift assignments, staff lists, filtering, undo and batch editing.
- Coverage monitoring and scheduling checks, with PDF and CSV export in supported environments.

**Technology:** HTML · CSS · JavaScript

[View project showcase](https://github.com/eirini-chrysovalanto-efthymiou/shift-planner-showcase)

*Both are development showcases. Source code, private application links and business or employee data remain private.*

## Languages

Greek (native) · English — Proficiency (C2)
