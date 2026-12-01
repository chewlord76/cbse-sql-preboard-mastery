# CBSE Class 12 Computer Science (083) — SQL Pre-Board Mastery Lab

**Live Interactive Website:** https://chewlord76.github.io/cbse-sql-preboard-mastery/  
**5-Step Pipeline Mini Visualizer:** https://chewlord76.github.io/cbse-sql-preboard-mastery/pipeline-mini.html

An interactive visual study lab, cheat sheet, and hard-problem solver for **Unit 3: Database Management (20 Marks)** based on **Sumita Arora Class 12 Computer Science (Chapters 11–15, pages 501–638)** and **CBSE 083 Previous Year Questions (PYQs)**.

Built to make the hardest SQL concepts—especially `GROUP BY`, `HAVING`, `JOIN`s, `NULL` edge cases, `ALTER TABLE`, and Python–MySQL connectivity—crystal clear before exams.

---

## What's Included

| File | Description |
| :--- | :--- |
| [`index.html`](./index.html) | Full 5-tab interactive **SQL Mastery Lab** + **Print / Save PDF** complete study packet |
| [`pipeline-mini.html`](./pipeline-mini.html) | Compact 5-step interactive **SQL Execution Pipeline** (`FROM -> WHERE -> GROUP BY -> HAVING -> SELECT & ORDER BY`) |

### Features inside `index.html`
1. **`GROUP BY` & `HAVING` Visual Bucket Machine**
   - Uses all 14 rows of Sumita Arora's `empl` table (p. 549).
   - Toggle `WHERE`, `GROUP BY` (including nested `GROUP BY deptno, job`), `HAVING`, and `ORDER BY` to watch rows filter, fall into colored buckets, and collapse into summary rows.
   - Interactive toggles for the **`NULL` aggregate trap** (`COUNT(*)` vs `COUNT(comm)` vs `AVG(comm)`) and the **illegal non-group column trap** (`SELECT ename, SUM(sal) ... GROUP BY deptno`).
2. **`JOIN` Visualizer + Degree & Cardinality Calculator**
   - Uses CBSE Delhi 2015's `WORKER` (6 cols, 7 rows) & `DEPT` (3 cols, 5 rows) tables (Book p. 610–611).
   - Compare **Cartesian Product** (`35` rows, `9` cols), **Equi-Join** (duplicate `DCODE` column), **Natural Join** (duplicate `DCODE` merged, `8` cols), and **`JOIN + GROUP BY + HAVING`**.
3. **12 Hard Book & CBSE PYQ Solved Problems**
   - Decoded from the unsolved & rotated textbook exercises (p. 564, 586–590, 606–619, 626–638), including `Employees`/`EmpSalary`, `Personal`/`Job`, `EXAM_RESULTS`, `EMPL`/`DEPT` (`JOIN + GROUP BY`), `WHERE` vs `HAVING` textbook traps, and Python `rowcount`/`commit()` bugs.
4. **All 5 Chapters Simplified + Page Map**
   - Complete breakdown of Chapters 11–15 with exam weights and a **Print / Save PDF** button.
5. **20 Exam Traps Rapid Self-Test**
   - Instant-feedback MCQ drill covering the 20 most common pre-board traps.

---

## Sumita Arora Chapter & Page Map (Unit 3)

| Chapter | Topic | Book Pages | Exam Weight |
| :--- | :--- | :---: | :--- |
| **Ch 11** | Relational Databases (Keys, Degree/Cardinality, Views, DDL/DML/TCL) | 501–520 | Theory (3–4M) |
| **Ch 12** | Simple Queries in SQL (`CHAR/VARCHAR`, `NULL`, `LIKE`, `BETWEEN`, Aggregates) | 521–564 | Output & Queries (6–8M) |
| **Ch 13** | Table Creation & DML (`CREATE`, Constraints, `INSERT/UPDATE/DELETE`, `ALTER`) | 565–592 | DDL/DML (4–5M) |
| **Ch 14** | Grouping Records, Joins in SQL (`GROUP BY`, `HAVING`, Cartesian/Equi/Natural Join) | 593–619 | **High-Yield** (6–8M) |
| **Ch 15** | Interface Python with MySQL (`connect`, `cursor`, `fetch*`, `rowcount`, `commit`) | 621–638 | Python-SQL (4–5M) |

---

## Core Mental Models (60-Second Recap)

### 1. SQL Execution Order vs Writing Order
You **write**: `SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY`  
SQL **executes**:
1. **`FROM`** — Load table(s) (or Cartesian product if >1 table)
2. **`WHERE`** — Filter individual **rows** *before* grouping (**no aggregates allowed!**)
3. **`GROUP BY`** — Put surviving rows into **buckets**
4. **`HAVING`** — Filter whole **buckets** (*uses `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`*)
5. **`SELECT`** — Squash each surviving bucket to **1 summary row**
6. **`ORDER BY`** — Sort the final output

### 2. Join Degree & Cardinality Cheat Formulas
Given Table $A$ ($d_1$ cols, $r_1$ rows) and Table $B$ ($d_2$ cols, $r_2$ rows) with $k$ common columns:
- **Cartesian Product (`FROM A, B`)**: Degree $= d_1 + d_2$, Cardinality $= r_1 \times r_2$
- **Equi-Join (`WHERE A.col = B.col`)**: Degree $= d_1 + d_2$ *(keeps duplicate column!)*
- **Natural Join (`A NATURAL JOIN B`)**: Degree $= d_1 + d_2 - k$ *(removes duplicate column!)*

---

## Quick Start

Open `index.html` directly in any browser (Chrome, Edge, Firefox) — no build step or server required!
