# Demonstration Dataset
`als_demo.csv` is the input file for `ALS_Healthcare_Interoperability_Pipeline.ipynb`.
It is a REDCap-style CSV export of a small, fictional ALS study. 

## Origin
The records are fictional. The project group designed the REDCap form, 
invented the four patients, entered their data and exported the CSV.
The file contains no real patient data. It is for demonstrating the workflow only
and must not be used to draw clinical conclusions.

## Changes made for publication
- Names were replaced with placeholders (given names Anna, Bianca, Chiara
  and Dario; the family name `Demo` for all four).
- Birth dates were rebuilt from the enrollment date and age.
- All study dates were shifted by a per-patient offset that preserves the intervals
  between visits.
- The MRI filename field contains the placeholder `mri_image_placeholder.jpg`.
  No images are included. 

## File structure
The file has 42 rows and 83 columns. It follows the REDCap longitudinal export
format: each row is one event or one instance of a repeating instrument, and
the column headers and answer text are in Italian, as in the original form.

| Event (`Event Name`) | Meaning | Rows |
|---|---|---|
| `Arruolamento` | Enrollment: demographics, diagnosis, SOD1 mutation, baseline visit, plus repeating `Comorbidità` and `Farmaci` rows | 26 |
| `Follow-up` | Three follow-up visits per patient | 12 |
| `Fine studio` | End of study: date of completion and a patient-experience questionnaire | 4 |

Records 1-4 each have one enrollment visit, three follow-ups and one end-of-study row. 

## Main column groups
- **Identification:** `Record ID`, `Event Name`, `Repeat Instrument`, `Repeat Instance`.
- **Demographics:** `Nome`, `Cognome`, `Data di nascita`, `Sesso`, `Età`, weight,
  height, BMI, smoking.
- **Study dates:** `Data arruolamento`, `Data diagnosi SLA-SOD1mut` and, for each visit,
  `Data visita & esami`.
- **Clinical and laboratory measures:** forced vital capacity, MRC muscle strength,
  dysphagia, dysphonia, dyspnoea, CRP, ESR, neurofilaments (blood and CSF), mutated SOD1 protein.
- **ALSFRS-R-style items:** one column per functional item (speech, salivation,
  swallowing, handwriting, and so on).
- **ALSAQ-5:** five questionnaire items plus `Punteggio finale`, the total score used
  by the notebook.
- **End-of-study questionnaire:** `Data di compilazione` and the patient-experience questions.

## Fields used by the notebook
- **ALSAQ-5 score:** `Punteggio finale`, taken from enrollment and follow-up rows.
  Values in the file range from 3 to 20. Records 1 and 3 also have a score on the
  `Fine studio` row, which the notebook does not use.
- **Dates:** `Data arruolamento` for the enrollment score (`yyyy-mm-dd`) and
  `Data visita & esami` for follow-up scores (`dd-mm-yyyy`).
- **Patient fields:** `Record ID` and `Nome`, which become FHIR
  `Patient` data.

## Things to know
- **Mixed date formats.** Follow-up visit dates use `dd-mm-yyyy`, whereas other dates
  (birth, enrollment, end of study) use `yyyy-mm-dd`. The notebook converts follow-up
  dates to ISO format for FHIR.
- **Scores are not recalculated.** The total in `Punteggio finale` is read as exported.
  It is not recomputed from the five item columns.
- **Records differ in completeness.** The end-of-study questionnaire is filled in for all
  four patients, but only records 1 and 3 have an end-of-study score.
- **Do not edit the layout.** The notebook reads some fields by column position and others
  by exact header, so do not reorder, rename or delete columns. 
