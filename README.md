# 🔍 BF-DBMS — Behavioural Fingerprint Database Management System

> A pattern-based criminal intelligence system built with HTML, CSS, JavaScript and SQLite (sql.js)

---

## 📌 What is BF-DBMS?

**BF-DBMS** stands for **Behavioural Fingerprint Database Management System**.

Just like a physical fingerprint is unique to every person, a **behavioural fingerprint** is a unique pattern of how a criminal *behaves* — how they plan crimes, evade police, communicate, and interact with others. No two criminals behave exactly the same way.

BF-DBMS stores, manages, and analyses criminal subject profiles based on their **behavioural patterns** to help identify risks and predict future criminal activity.

---

## 🚀 Live Demo

🌐 [https://shresalix2006.github.io/Behaviour-Fingerprint-Database-Management-System](https://shresalix2006.github.io/Behaviour-Fingerprint-Database-Management-System)

---

## ✨ Features

| Feature | Description |
|---|---|
| 📊 Dashboard | Live overview of all subjects, patterns, incidents and activity heatmap |
| 🔎 Search | Search any subject by ID and view their full profile |
| 💻 SQL Terminal | Write and run real SQL queries directly in the browser |
| ➕ Add Subject | Insert new subjects and traits into the database via form |
| 🔮 Predictive Analysis | Risk scoring, reoffence forecasting and next crime prediction |
| 💾 Persistent Storage | Database auto-saves to localStorage — data survives page reload |

---

## 🗄️ Database Schema

The system uses **SQLite** (via sql.js) running entirely in the browser with 5 tables:

### `subjects`
| Column | Type | Description |
|---|---|---|
| subject_id | TEXT PK | Unique ID e.g. SBJ-00441 |
| alias | TEXT | Codename e.g. Nightfall |
| threat_score | INTEGER | Risk score 0–100 |
| pattern_code | TEXT | Assigned behaviour pattern |
| status | TEXT | flagged / active / monitor / closed |
| intake_date | TEXT | Date added to system |
| intake_ref | TEXT | Reference number |

### `behavioral_traits`
| Column | Type | Description |
|---|---|---|
| id | INTEGER PK | Auto increment |
| subject_id | TEXT FK | Links to subjects |
| trait_name | TEXT | e.g. Deception Index |
| score | INTEGER | Score 0–100 |

### `incidents`
| Column | Type | Description |
|---|---|---|
| id | INTEGER PK | Auto increment |
| subject_id | TEXT FK | Links to subjects |
| event_time | TEXT | When it happened |
| event_name | TEXT | Name of the event |
| severity | TEXT | critical / high / medium / low |
| detail | TEXT | Full description |

### `crimes`
| Column | Type | Description |
|---|---|---|
| id | INTEGER PK | Auto increment |
| subject_id | TEXT FK | Links to subjects |
| crime_type | TEXT | Type of crime |
| description | TEXT | Full details |
| date_logged | TEXT | Date of crime |
| location | TEXT | Where it happened |
| case_ref | TEXT | Case reference number |
| verdict | TEXT | Convicted / Under Trial / Acquitted / Cautioned |

### `patterns`
| Column | Type | Description |
|---|---|---|
| pattern_code | TEXT PK | e.g. BP-EVADE-7 |
| pattern_name | TEXT | Full name |
| confidence | INTEGER | Match confidence % |
| severity | TEXT | critical / high / medium |

---

## 👥 Pre-loaded Subjects

| Subject ID | Alias | Threat Score | Pattern | Status |
|---|---|---|---|---|
| SBJ-00441 | Nightfall | 91 | BP-EVADE-7 | Flagged |
| SBJ-01192 | Ironclad | 83 | BP-AGGR-2 | Active |
| SBJ-00788 | Sable | 67 | BP-FRAUD-4 | Monitor |
| SBJ-02034 | Coldwave | 62 | BP-PLAN-9 | Active |
| SBJ-00319 | Ashford | 34 | BP-SURVL-1 | Monitor |

---

## 🔮 Predictive Analysis

The predictive engine calculates a **risk score (0–100)** for each subject using a weighted formula:

| Factor | Weight |
|---|---|
| Threat Score | 30% |
| Convictions | 20% |
| Deception Index | 15% |
| Aggression Index | 15% |
| Risk Tolerance | 12% |
| Network Depth | 8% |

It then outputs:
- **Overall Risk Score** with gauge visualization
- **30 / 60 / 90 day reoffence probability**
- **Risk factor breakdown**
- **Predicted next crime type** based on behaviour pattern
- **System recommendation** — Escalate / Increase Monitoring / Continue / Routine
- **Full past crime record**

---

## 💻 Sample SQL Queries

```sql
-- All high threat subjects
SELECT subject_id, alias, threat_score, status
FROM subjects
WHERE threat_score > 70
ORDER BY threat_score DESC;

-- Join subjects with their traits
SELECT s.subject_id, s.alias, t.trait_name, t.score
FROM subjects s
JOIN behavioral_traits t ON s.subject_id = t.subject_id
WHERE t.score > 80
ORDER BY t.score DESC;

-- Count crimes per subject
SELECT subject_id, COUNT(*) AS total_crimes,
  SUM(CASE WHEN verdict='Convicted' THEN 1 ELSE 0 END) AS convictions
FROM crimes
GROUP BY subject_id
ORDER BY total_crimes DESC;

-- Threat score statistics
SELECT AVG(threat_score) AS avg_score,
  MAX(threat_score) AS max_score,
  MIN(threat_score) AS min_score,
  COUNT(*) AS total
FROM subjects;
```

---

## 🛠️ How to Run Locally

1. Clone the repository:
```bash
git clone https://github.com/shresalix2006/Behaviour-Fingerprint-Database-Management-System.git
```

2. Open in **VS Code**

3. Install the **Live Server** extension by Ritwick Dey

4. Click **"Go Live"** at the bottom right of VS Code

5. Opens at `http://127.0.0.1:5500/index.html` ✅

> No Node.js, no npm, no backend required. Everything runs in the browser.

---

## 🧰 Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling and animations |
| JavaScript (ES6) | Logic and interactivity |
| sql.js (SQLite) | In-browser SQL database engine |
| localStorage | Data persistence across sessions |
| Google Fonts | Black Ops One, Oswald, Courier Prime |

---

## 📁 Project Structure

```
Behaviour-Fingerprint-Database-Management-System/
└── index.html       # Complete single-file application
```

---

## 👩‍💻 Author

**Shreshta** — [@shresalix2006](https://github.com/shresalix2006)

---

## 📄 License

This project is for educational purposes as part of a DBMS course project.
