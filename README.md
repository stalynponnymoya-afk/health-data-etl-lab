# health-data-etl-lab

[Español](#español) · [English](#english)

## Español

Programa práctico de 11 semanas de ciencia de datos en salud: un pipeline ETL que lleva historias clínicas sintéticas de **Synthea** a capas **bronze → silver → gold**, a **HL7 FHIR R4**, consulta FHIR con SQL mediante vistas estándar **SQL on FHIR**, trabaja terminologías **SNOMED CT-AU / LOINC** vía el **NCTS** australiano (incluidos los temas del curso *Advanced FHIR Terminology* de la ADHA), integra un **extracto de laboratorio** con mapeo LOINC y armonización a unidades SI (UCUM), lo lleva al **OMOP CDM v5.4**, construye un **modelo de reingreso a 30 días** reportado con la estructura de **TRIPOD+AI**, y cierra con un **caso periodontal sobre AU Core** validado con el validador oficial de HL7, que documenta qué datos dentales caben en el estándar nacional australiano y cuáles no.

Todo corre gratis en **Google Colab**, sin Docker.

### Semanas

1. `S01_synthea_extract_load.ipynb` — Extract & Load a bronze (Parquet), SHA-256, manifiesto y conciliación.
2. `S02_data_quality.ipynb` — Calidad de datos con el marco de Kahn y `pandera`.
3. `S03_medallion_duckdb.ipynb` — Capas silver y gold en DuckDB con pruebas de datos.
4. `S04_fhir_api_extract.ipynb` — API REST FHIR (paginación) y aplanado de Bundles.
5. `S05_sql_on_fhir.ipynb` — NDJSON tipo `$export`, `ViewDefinition`s de SQL on FHIR con un *view runner* propio comprobado contra las pruebas oficiales, SQL en DuckDB, trampas del SQL directo sobre JSON y criterios para elegir API, `$export`, vistas u OMOP.
6. `S06_terminologies.ipynb` — Verhoeff, Mod 10, `$lookup`, `$validate-code` y `$expand` con ECL en el NCTS; `CodeSystem`, composición de `ValueSet`, fuerza de *binding* de AU Core, `$subsumes`, `$closure`, versiones y doble codificación.
7. `S07_loinc_lab_harmonization.ipynb` — Extracto de laboratorio simulado, ejes LOINC, *crosswalk* con revisión humana, validación NCTS/SPIA, armonización SI con UCUM, cuarentena, precedencia entre fuentes, conformidad con `au-fhir-test-data` de HL7 Australia, y `CodeSystem` + `ConceptMap` con `$translate`.
8. `S08_omop_etl.ipynb` — ETL a OMOP CDM v5.4 con reglas de OHDSI ETL-Synthea, `SOURCE_TO_CONCEPT_MAP` para códigos locales y chequeos estilo DQD.
9. `S09_cohort_model.ipynb` — Cohorte sin fuga temporal, validación agrupada por paciente, calibración y ficha TRIPOD+AI.
10. `S10_pipeline_end_to_end.ipynb` — Paquete `healthetl` (incluye el módulo de laboratorio y el *crosswalk* versionado), `pytest`, manifiesto de ejecución y GitHub Actions.
11. `S11_dental_au_core.ipynb` — AU Core 2.0.0 leído como datos, periodontograma simulado convertido en recursos FHIR, validador oficial de HL7 con casos rotos a propósito, terminología contra el NCTS y tabla de brechas dentales con un informe de evidencia en inglés para Sparked.

### Cómo empezar

1. Sube este repo a tu GitHub.
2. En Colab: **Archivo → Abrir notebook → GitHub** y elige `S01`.
3. La primera celda monta tu Google Drive; los datos se guardan en `MyDrive/health-data-etl-lab/data/` y persisten entre sesiones.
4. Semanas 6, 7 y 11: guarda `NCTS_CLIENT_ID` y `NCTS_CLIENT_SECRET` en **Colab → Secrets** (icono de llave). Nunca en el código.
5. Ejecuta los notebooks en orden: cada semana usa lo que produjo la anterior. La semana 11 es la excepción: genera sus propios datos y puede ejecutarse sola.

### Reglas del repo

- `data/` nunca se versiona (ver `.gitignore`), aunque los datos sean sintéticos. Excepciones controladas, porque son metadatos sin pacientes: las vistas `views/*.json` de la semana 5 y el *crosswalk* LOINC revisado, que se promueve a `src/healthetl/reference/` en la semana 10.
- Ningún secreto en notebooks ni en el historial de git.
- Un commit por semana con mensaje *Conventional Commits* (`feat(s01): ...`).

### Datos

Synthea sample data (MITRE), CSV y FHIR R4, noviembre 2021: 1.163 pacientes en CSV, 555 en FHIR. Datos sintéticos, sin pacientes reales. Walonoski J. et al., *JAMIA* 2018;25(3):230–238.

El extracto del laboratorio de la semana 7 es **simulado** (semilla fija) a partir de Synthea, con un laboratorio ficticio. En tiempo de ejecución, la semana 5 clona `FHIR/sql-on-fhir.js` (solo lee sus pruebas JSON) y la semana 7 clona `hl7au/au-fhir-test-data` (solo lee recursos `Observation`); ninguno de los dos se redistribuye aquí. La semana 11 descarga los paquetes de AU Core 2.0.0 y AU Base 6.0.0, el validador FHIR 7.0.8 (con comprobación de su SHA-256) y un commit fijo de `HL7/dental-data-exchange` (solo lee su ValueSet de piezas dentales); su paciente y su clínica son **simulados**.

### Probado con

Python 3.13 en dos combinaciones: pandas 2.2 / DuckDB 1.1 / scikit-learn 1.6 / pandera 0.24, y pandas 3.0 / DuckDB 2.0 / scikit-learn 1.9 / pandera 0.35; `fhirpathpy` 2.2.4 en ambas. Las llamadas a HAPI FHIR y NCTS (incluidas SPIA, `$subsumes`, `$expand` con ValueSet en línea y el *binding* de AU Core) se probaron contra servidores simulados que imitan el estándar; las respuestas reales del NCTS pueden diferir en detalle. La semana 11 se probó con Java 21 y el validador 7.0.8 usando una caché local de paquetes, porque los registros de paquetes FHIR no eran accesibles desde el entorno de prueba; en Colab el validador descarga los paquetes oficiales, y los avisos pueden variar.

### Aviso

Material educativo. El modelo de la semana 9 no debe usarse para decisiones clínicas, las conversiones de unidades de la semana 7 no sustituyen la validación de un laboratorio acreditado, y el estadio periodontal de la semana 11 es una simplificación educativa que no sustituye el diagnóstico clínico.

## English

An 11-week hands-on health data science program: an ETL pipeline that takes synthetic clinical records from **Synthea** through **bronze → silver → gold** layers and into **HL7 FHIR R4**, queries FHIR with SQL through standard **SQL on FHIR** views, works with **SNOMED CT-AU / LOINC** terminologies via the Australian **NCTS** (including the topics of the ADHA *Advanced FHIR Terminology* course), integrates a **laboratory extract** with LOINC mapping and harmonization to SI units (UCUM), loads it into the **OMOP CDM v5.4**, builds a **30-day readmission model** reported using the **TRIPOD+AI** structure, and closes with a **periodontal case on AU Core** checked with the official HL7 validator, documenting which dental data fit the Australian national standard and which do not.

Everything runs for free in **Google Colab**, without Docker.

### Weeks

1. `S01_synthea_extract_load.ipynb` — Extract & Load to bronze (Parquet), SHA-256, manifest and reconciliation.
2. `S02_data_quality.ipynb` — Data quality with the Kahn framework and `pandera`.
3. `S03_medallion_duckdb.ipynb` — Silver and gold layers in DuckDB with data tests.
4. `S04_fhir_api_extract.ipynb` — FHIR REST API (paging) and Bundle flattening.
5. `S05_sql_on_fhir.ipynb` — `$export`-style NDJSON, SQL on FHIR `ViewDefinition`s with a custom *view runner* checked against the official test suite, SQL in DuckDB, pitfalls of running SQL directly on JSON, and criteria for choosing the API, `$export`, views or OMOP.
6. `S06_terminologies.ipynb` — Verhoeff, Mod 10, `$lookup`, `$validate-code` and `$expand` with ECL on the NCTS; `CodeSystem`, `ValueSet` composition, AU Core binding strength, `$subsumes`, `$closure`, versions and dual coding.
7. `S07_loinc_lab_harmonization.ipynb` — Simulated laboratory extract, LOINC axes, *crosswalk* with human review, NCTS/SPIA validation, SI harmonization with UCUM, quarantine, precedence between sources, conformance with HL7 Australia's `au-fhir-test-data`, and `CodeSystem` + `ConceptMap` with `$translate`.
8. `S08_omop_etl.ipynb` — ETL to OMOP CDM v5.4 following the OHDSI ETL-Synthea rules, `SOURCE_TO_CONCEPT_MAP` for local codes, and DQD-style checks.
9. `S09_cohort_model.ipynb` — Cohort without temporal leakage, patient-grouped validation, calibration and a TRIPOD+AI model card.
10. `S10_pipeline_end_to_end.ipynb` — `healthetl` package (including the laboratory module and the versioned *crosswalk*), `pytest`, run manifest and GitHub Actions.
11. `S11_dental_au_core.ipynb` — AU Core 2.0.0 read as data, a simulated periodontal chart turned into FHIR resources, the official HL7 validator with deliberately broken cases, terminology checked against the NCTS, and a dental gap table with an English evidence report for Sparked.

### Getting started

1. Upload this repo to your GitHub.
2. In Colab: **File → Open notebook → GitHub** and choose `S01`.
3. The first cell mounts your Google Drive; data are saved to `MyDrive/health-data-etl-lab/data/` and persist between sessions.
4. Weeks 6, 7 and 11: store `NCTS_CLIENT_ID` and `NCTS_CLIENT_SECRET` in **Colab → Secrets** (key icon). Never in the code.
5. Run the notebooks in order: each week uses what the previous one produced. Week 11 is the exception: it generates its own data and can run on its own.

### Repo rules

- `data/` is never versioned (see `.gitignore`), even though the data are synthetic. Controlled exceptions, because they are metadata with no patients: the week 5 `views/*.json` views and the reviewed LOINC *crosswalk*, which is promoted to `src/healthetl/reference/` in week 10.
- No secrets in notebooks or in the git history.
- One commit per week with a *Conventional Commits* message (`feat(s01): ...`).

### Data

Synthea sample data (MITRE), CSV and FHIR R4, November 2021: 1,163 patients in CSV, 555 in FHIR. Synthetic data, no real patients. Walonoski J. et al., *JAMIA* 2018;25(3):230–238.

The week 7 laboratory extract is **simulated** (fixed seed) from Synthea, with a fictitious laboratory. At run time, week 5 clones `FHIR/sql-on-fhir.js` (it only reads its JSON tests) and week 7 clones `hl7au/au-fhir-test-data` (it only reads `Observation` resources); neither is redistributed here. Week 11 downloads the AU Core 2.0.0 and AU Base 6.0.0 packages, FHIR Validator 7.0.8 (with a SHA-256 check) and a pinned commit of `HL7/dental-data-exchange` (it only reads its tooth ValueSet); its patient and practice are **simulated**.

### Tested with

Python 3.13 in two combinations: pandas 2.2 / DuckDB 1.1 / scikit-learn 1.6 / pandera 0.24, and pandas 3.0 / DuckDB 2.0 / scikit-learn 1.9 / pandera 0.35; `fhirpathpy` 2.2.4 in both. Calls to HAPI FHIR and the NCTS (including SPIA, `$subsumes`, `$expand` with an inline ValueSet, and the AU Core binding) were tested against mock servers that imitate the standard; real NCTS responses may differ in detail. Week 11 was tested with Java 21 and validator 7.0.8 using a local package cache, because the FHIR package registries were not reachable from the test environment; in Colab the validator downloads the official packages, and the warnings may vary.

### Disclaimer

Educational material. The week 9 model must not be used for clinical decisions, the week 7 unit conversions are no substitute for validation by an accredited laboratory, and the week 11 periodontal stage is an educational simplification that does not replace a clinical diagnosis.
