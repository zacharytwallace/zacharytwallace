<h2 align="center">Zachary T. Wallace</h2>
<p align="center"><b>Data &amp; Analytics Engineer</b> · Healthcare &amp; Enterprise Data · Atlanta, GA</p>
<p align="center">
  <a href="https://zacharytwallace.github.io/resume.pdf">Résumé (PDF)</a> ·
  <a href="https://zacharytwallace.github.io">Website</a> · <a href="https://www.linkedin.com/in/zacharytwallace">LinkedIn</a> ·
  <a href="https://orcid.org/0009-0000-6173-3089">ORCID</a>
</p>

I build data pipelines that replace manual reporting with processes that are validated, repeatable, and easy to hand off. Four years supporting production network infrastructure at Clemson University taught me to design for uptime and for failure.

**How I build:** validate data at the boundary · make jobs re-runnable · document so someone else can own it.

---

### Now

**Next up:** gold and silver price pipeline on Snowflake and Airflow, with incremental loads and backfills.<br>
**Research** *(DS@GT ARC)*: Biomedical relation extraction and knowledge graphs for the GutBrainIE task, targeting CLEF 2027.

---

### Selected work

**[Healthcare data pipeline](https://github.com/zacharytwallace/healthcare-data-pipeline)**: Synthea patient data → Databricks (Unity Catalog, bronze/silver/gold) → dbt models with 25 tests → AI/BI dashboard. Runs daily as a Databricks Job defined in an Asset Bundle; CI runs every model and test on every push.<br>
<sub>Databricks · dbt · SQL · Python · DuckDB · GitHub Actions · <a href="https://zacharytwallace.github.io/healthcare-pipeline.html">Case study</a></sub>

**Kronos leave report** *(Clemson University)*: Python script that replaced a manual pay-period task. It filters a 1,100+ record pending-leave export to the pay period and counts unapproved requests by supervisor, flagging which supervisors still had requests waiting on them.<br>
<sub>Python · pandas</sub>

**[Patient-Portal](https://github.com/zacharytwallace/Patient-Portal)** *(CS 6440 team project; primary developer)*: Pulls SMART on FHIR R4 `Patient`, `Observation`, and `Condition` resources into a React app backed by Supabase/PostgreSQL with row-level security. LLM lab-result explanations are scoped as patient education, not diagnosis.<br>
<sub>FHIR R4 · PostgreSQL/Supabase · React · Claude API · Cloudflare</sub>

**[Cimic](https://devpost.com/software/cimic)** *(AI ATL 2025 hackathon, MLH Best Use of ElevenLabs winner; team of 4)*: Atlanta policy simulator that maps city zones and lets AI-voiced resident personas react to proposals like transit and affordable housing. I prepared the city demographic GeoJSON data in Python and built the per-zone data panels, the traffic-flow calculation, and the road-data loading view.<br>
<sub>Python · TypeScript · React · Leaflet · GeoJSON</sub>

**[HPC Job Submission Validator](https://github.com/Human-Augment-Analytics/admin-high-performance-computing/tree/main/HPC_Job_Submission)**: CLI that catches errors in SLURM job scripts before they burn shared cluster time on Georgia Tech's PACE cluster.<br>
<sub>Python · SLURM</sub>

**[LLM vs. Expert Instruction](https://swing-cue-lab.zacharytristanwallace.workers.dev)**: Live study app that generated 90 lessons (2 models × 3 conditions × 3 scenarios), with a blind, rubric-scored evaluation of a balanced 36-lesson subset.<br>
<sub>Cloudflare Workers AI · JavaScript</sub>

---

### Stack

<p align="center">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="dbt" src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white">
  <img alt="Databricks" src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="HL7 FHIR R4" src="https://img.shields.io/badge/HL7_FHIR_R4-E8412C?style=flat-square">
  <img alt="Claude API" src="https://img.shields.io/badge/Claude_API-191919?style=flat-square&logo=anthropic&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white">
</p>
<p align="center"><sub>Building now: Snowflake · Airflow · dbt</sub></p>
