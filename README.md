# ALS Healthcare Interoperability Pipeline
Python notebook for extracting longitudinal ALSAQ-5 scores from REDCap-style CSV exports, visualising trajectories, and preparing linked FHIR resources. 

## Overview
The notebook reads a REDCap-style CSV export, separates enrollment and follow-up records, collects each patient's ALSAQ-5 scores and dates, and plots the score trajectories across study events. 

It also contains an optional stage that creates FHIR 'Patient' resources and 'Observation' resources linked to them. The input is a CSV export. The project does not connect to REDCap API.

## Workflow
CSV export -> enrollment/follow-up extraction -> score and date organisation -> trajectory plot -> FHIR Patient creation -> linked FHIR Observation creation

## Repository Contents
- `ALS_Healthcare_Interoperability_Pipeline.ipynb`: the full workflow.
- `data/als_demo.csv`: anonymised demonstration dataset (4 fictional records).
- `data/README.md`: input layout and anonymisation details.
- `requirements.txt`: Python dependencies

## Data
`data/als_demo.csv` contains fictional records created by the project group in REDCap. It does not contain real patient data. For publication, names were replaced, birth dates were rebuilt from the enrollment date and age, and all study dates were shifted by a per-patient offset that preserves the intervals between visits. Imaging names were replaced with a placeholder. 

The dataset contains clinical-style values for demonstration only. It must not be used to draw clinical conclusions. 

## Running in Google Colab
1. Download `data/als_demo.csv` from this repository to your computer.
2. Open the notebook in Colab (File -> Open notebook -> GitHub)
3. Run the cells in order, and select `als_demo.csv` when the upload cell asks for it.

## Running locally
```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open the notebook and run the cells in order. Outside Colab the notebook reads `data/als_demo.csv` directly. 

## Optional FHIR upload
The notebook can create Patient and Observation resources on a public FHIR test server ('https://hapi.fhir.org/baseR5/').

Uploads are disabled by default: 'ENABLE_FHIR_UPLOAD = False'. The two upload cells stop with an error until you set it to 'True'.

Before enabling uploads:
- Confirm that all input data are synthetic.
- Review the destination server.
- Remember that public test servers are shared, are not for production use, and may be purged without notice.

Never send confidential clinical data to a public test server. 

### How resources are represented
- **Patient:** the given name comes from the CSV. The family name is a project label built from the record ID, for example '1-MEET2025_26'. It is not a real surname. The REDCap record ID is also stored in 'Patient.Identifier'.
- **Observation:** one resource per ALSAQ-5 score, linked to its patient, with the score as 'valueInteger' and the visit date as 'effectiveDateTime'.
- **Observation code:** a project-specific local code ('alsaq5-total-raw'). It is not a LOINC or SNOMED CT code. The code-system URI is a placeholder ('https://example.org/...') and should be replaced if the project is developed further.

## Limitations
- The parser is tailored to one CSV export layout. It uses a mixture of fixed column positions and exact header names. 
- ALSAQ-5 scores are read from the exported total-score field and are not recalculated from individual questionnaire items. The scoring convention of that field should be verified before scores are interpreted.
- The plot uses study-event order, not elapsed calendar time.
- Date-only source values are stored with an assumed time ('T12:00:00Z').
- Resources are built with 'model_construct()', so complete FHIR validation is not guaranteed.
- Duplicate handling depends on the server's response and is not a deduplication mechanism. Running the upload twice can create extra resources.
- The anonymised dataset is small (four records) and illustrates the workflow only.
- This is an educational prototype, not a clinically validated or production-ready application.

## Author and Project Context
**Author:** Agata Sawicka

This project was developed for the course *Informatica Medica* at the University of Pavia. 

The REDCap data-collection form was designed by the project group, which also entered the fictional records and exported the CSV file. I wrote all of the Python code in this notebook: the CSV parsing, score and date organisation, the trajectory plot, and the FHIR Patient and Observation generation. 
