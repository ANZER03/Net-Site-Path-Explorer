## PFE — Network Site Path Finder (Oracle/MySQL, Java Swing)

Professional-grade desktop tool to automate a manual network analysis task: discover and store all possible connectivity paths between network sites based on link data. The application supports Oracle and MySQL backends, provides a user-friendly Swing UI for data import/export, and persists computed results for auditing and reporting.

### Key Capabilities
- **Compute paths**: Find all reachable paths for a single site (interactive) or for all sites (batch with cancel/rollback).
- **CSV import/export**:
  - Import `SITE` and `LIEN` data from CSV files.
  - Export computed `RESULTAT` rows to a timestamped CSV.
- **Multi-DB support**: Oracle and MySQL with per-DB table creation helpers.
- **Config persistence**: Credentials and DB info stored in `config.properties`.

---

### Architecture Overview
- UI (Java Swing):
  - `pfe.connexion_interface` — Connection screen (select DB, enter credentials, load/save `config.properties`).
  - `pfe.Menu_global` — Main menu: import/export, compute paths (per site / all sites), create/drop tables.
  - `pfe.result_win` — Compute and display paths for a single site.
  - `pfe.CSVImporter` — Import data from CSV into `SITE`/`LIEN` tables.
  - `pfe.StorageLocationChooser` — Export `RESULTAT` table to CSV at a chosen directory.
  - `pfe.main` — Entry point to launch `connexion_interface`.
- Data access and utilities:
  - `pfe.connection` — JDBC connections (Oracle/MySQL), schema management, and core graph operations shared by batch jobs.

Module declaration: `src/module-info.java` declares requirements (java.sql, java.desktop, com.oracle.database.jdbc, java.prefs, java.xml).

---

### Data Model (Database Tables)
The application expects three tables. DDL differs slightly between Oracle and MySQL (CLOB vs LONGTEXT, date formatting, etc.).

- `SITE(SITE_NAME, IP)` — Sites with their IP grouping.
- `LIEN(LIEN1, LIEN2)` — Undirected links between sites (edges).
- `RESULTAT(SITE, ID_TRAITEMENT, DATE_INSERT, CHEMIN)` — Persisted path computations.

Tables can be created via the UI: `Configuration → Créer les tables`.

---

### Core Algorithm — Path Discovery
The network is modeled as an undirected graph:
- Nodes: sites from `SITE`.
- Edges: links from `LIEN` (queried both as `LIEN1→LIEN2` and `LIEN2→LIEN1`).

For a selected site, the app:
1) Resolves the site’s IP group and fetches all sites sharing that IP (start candidates).
2) For each start site, performs a depth-first traversal (DFS) using recursion:
   - Maintains a current path list (`chemin`).
   - Adds neighbors; if a neighbor already exists in the current path, a cycle would form → the path is closed and emitted.
   - If a neighbor is new, it’s appended and recursion continues; leaf paths are closed and emitted.
   - Backtracking uses controlled removal of the last tokens to maintain correct path state.
3) Neighbors are de-duplicated per node fetch to reduce redundant traversal.

Output format per path is serialized as a flat sequence of tokens: `[[` site `-` neighbor `-` … `]]`. In the per-site UI, each closing `]]` is printed on a new line. In batch mode the paths are concatenated (space-separated between `]]`) and stored into `RESULTAT.CHEMIN` with an `ID_TRAITEMENT` and timestamp.

Complexity: DFS emits all simple paths; in dense graphs, the number of paths can grow combinatorially. The algorithm is effective for sparse to medium-density topologies common in operational datasets.

---

### CSV Formats
- `LIEN.csv` (semicolon `;` delimited): two columns per row
  - Column 1: `LIEN1`
  - Column 2: `LIEN2`
- `SITE.csv` (semicolon `;` delimited): two columns per row
  - Column 1: `SITE_NAME`
  - Column 2: `IP`

Use `Importer → CSV → LIEN` and `Importer → CSV → SITE` to load CSV files.

---

### Prerequisites
- JDK 17+ (recommended) with JavaFX not required (Swing is used)
- Oracle DB or MySQL 8.x running locally (defaults assume `localhost`)
- JDBC drivers available on the modulepath/classpath:
  - Oracle: `com.oracle.database.jdbc`
  - MySQL: `com.mysql.cj.jdbc.Driver`
- Optional: Eclipse IDE (project structured as a Java module project)

---

### Setup & Configuration
1) Clone or open the project directory in your IDE: `PFE/`.
2) Ensure JDBC drivers are resolvable by your runtime (modulepath/classpath consistent with `module-info.java`).
3) Configure credentials in-app or in `config.properties` at the project root:

```
mysql_db=etl
mysql_password=...
mysql_user=...
orcl_password=...
orcl_user=...
```

The connection screen reads and writes this file automatically.

---

### Running the Application
- From IDE: Run the `pfe.main` class.
- From command line (example, adjust paths and module names as needed):

```bash
java \
  -p "lib/*;bin" \
  -m PFE/pfe.main
```

If you are not using modules, run with a classpath including your compiled classes and JDBC drivers, and launch `pfe.main`.

---

### Using the Application
1) Launch → Connection screen (`connexion_interface`):
   - Choose DB type: Oracle or MySQL.
   - Enter username/password. For MySQL also enter database name.
   - Click “Se Connecter”. On success, the main menu opens.
2) In `Menu_global`:
   - Optional: `Configuration → Créer les tables` (creates `LIEN`, `SITE`, `RESULTAT`). Button auto-disables if tables already exist.
   - Import data:
     - `Importer → CSV → LIEN` then select link CSV.
     - `Importer → CSV → SITE` then select site CSV.
   - Compute paths:
     - Per site: `Chemin → Pour un site` → enter site name → “Chercher” to display all paths.
     - All sites: `Chemin → Pour tous` starts a batch insert into `RESULTAT`; a small panel shows progress with an “Arrêter” button to cancel. On cancel, the current `ID_TRAITEMENT` rows are deleted.
   - Export results: `Exporter → CSV` → choose directory → a timestamped CSV with all `RESULTAT` rows is created.

Notes:
- Oracle date format differs from MySQL when inserting timestamps; this is handled in code paths per DB.
- `ID_TRAITEMENT` is computed as MAX+1 per batch. Cancel removes rows for the current batch id.

---

### Project Layout

```
PFE/
  ├─ src/
  │  ├─ pfe/
  │  │  ├─ main.java                 # Entry point
  │  │  ├─ connexion_interface.java  # Connection UI
  │  │  ├─ Menu_global.java          # Main menu UI
  │  │  ├─ result_win.java           # Per-site path search UI
  │  │  ├─ CSVImporter.java          # CSV import (SITE/LIEN)
  │  │  ├─ StorageLocationChooser.java # CSV export (RESULTAT)
  │  │  └─ connection.java           # JDBC + schema + graph queries
  │  └─ module-info.java
  ├─ config.properties               # Saved credentials (auto-managed)
  └─ bin/                            # Compiled classes (if using Eclipse)
```

---

### Security & Data Quality
- Credentials stored in `config.properties` are plaintext; use OS-level protections or rotate credentials.
- CSV parsing assumes `;` delimiter and exactly two columns per row; validate your inputs.
- The path search enumerates many paths in dense graphs; consider input constraints to keep runtimes reasonable.

---

### Troubleshooting
- “Tables do not exist” → Use `Configuration → Créer les tables` for your selected DB.
- “Login failed” → Verify `localhost` DB is reachable and credentials are correct.
- “No paths shown” → Ensure `LIEN` and `SITE` data are loaded and the site name matches `SITE.SITE_NAME`.
- Export produces empty CSV → Ensure `RESULTAT` is populated (run per-site or batch path computation).

---

### License
Add your company’s or project’s license here.

---

### Acknowledgments
This project was initiated with engineering input from Orange for operational network path analysis.


