# Clinical Note Summarisation Pipeline

**Internship Project | Cynaris | 2026**

## 1. Project Overview

This project aims to develop an AI-powered clinical note summarisation pipeline that converts doctor consultation transcripts into structured clinical information and concise patient-record summaries.

The system will process consultation transcripts provided as text, identify relevant clinical information, extract key entities such as diagnoses, medications and follow-up instructions, and generate a readable summary.

The proposed solution combines Natural Language Processing (NLP), Named Entity Recognition (NER), and Large Language Models (LLMs) to support accurate and consistent clinical documentation.

## 2. Problem Statement

Clinical consultations often generate lengthy, unstructured notes or voice transcripts. Extracting important information from these transcripts and converting it into a consistent format can be time-consuming.

This project addresses that problem by developing a pipeline that:

- Identifies relevant clinical information from consultation transcripts.
- Extracts diagnoses, medications and follow-up instructions.
- Converts extracted information into structured JSON.
- Generates a concise clinical summary suitable for patient records.

## 3. Project Objectives

The primary objectives are to:

1. Develop a preprocessing pipeline for cleaning and preparing consultation transcripts.
2. Implement clinical Named Entity Recognition to identify relevant medical entities.
3. Extract structured information, including diagnoses, medication details and follow-up instructions.
4. Integrate an LLM-based component for contextual interpretation and summarisation.
5. Validate the extracted information against a predefined JSON schema.
6. Evaluate the system using a set of 30 test consultation notes.

## 4. Proposed Technical Approach

The proposed pipeline consists of the following stages:

1. **Input:** Receive a doctor consultation transcript as text.
2. **Preprocessing:** Clean and normalise the transcript.
3. **Clinical Information Extraction:** Identify diagnoses, medications and follow-up instructions using NLP and NER techniques.
4. **Contextual Processing:** Account for negation, uncertainty and historical references.
5. **Summarisation:** Generate a concise summary using an LLM.
6. **Validation:** Validate the structured output against a predefined schema.
7. **Output:** Produce structured JSON and a clinical summary paragraph.

The system is intended to support clinical documentation rather than make independent clinical decisions. It should not introduce diagnoses, medication instructions or other information that is not supported by the source transcript.

## 5. Technology Stack

The initial technology stack under consideration includes:

| Component | Technology |
|---|---|
| Programming language | Python 3.11 |
| Development environment | VS Code / Jupyter Notebook |
| NLP and NER | spaCy, medspaCy, scispaCy |
| LLM integration | To be finalised |
| Data processing | pandas, NumPy |
| Output validation | Pydantic |
| Model evaluation | scikit-learn and custom evaluation metrics |
| Version control | Git and GitHub |

The final selection of tools will be guided by the research and architecture evaluation conducted during Week 1.

## 6. Expected Output

For each consultation transcript, the pipeline is expected to generate:

- A structured JSON object containing diagnosis, medication and follow-up information.
- A concise clinical summary paragraph.

The output structure will be finalised during the initial design phase.

## 7. Evaluation Criteria

The system will be evaluated using 30 test consultation notes.

Proposed evaluation measures include:

- Precision, recall and F1-score for clinical entity extraction.
- Accuracy of extracted diagnosis, medication and follow-up fields.
- JSON schema validity.
- Medication detail accuracy, including dosage, frequency and duration.
- Handling of negation and missing information.
- Factual consistency and completeness of generated summaries.

## 8. Project Structure

```text
cynaris-internship-juandcouto/
├── README.md
├── requirements.txt
├── research/
├── docs/
├── data/
│   ├── raw/
│   ├── processed/
│   └── test/
├── notebooks/
├── src/
│   ├── preprocessing/
│   ├── extraction/
│   ├── summarisation/
│   ├── validation/
│   └── pipeline.py
├── tests/
└── evaluation/
```

## 9. Data Privacy and Safety

No real patient data will be used during development or testing. The project will use synthetic or otherwise appropriately permitted data.

The pipeline is designed as a clinical documentation support tool. All extracted information and generated summaries should remain traceable to the original transcript, with unsupported or uncertain information handled conservatively.

## 10. Current Development Status

**Week 1 – Research and Architecture Design**

- [x] Initial repository setup
- [ ] Review relevant research papers and existing implementations
- [ ] Define the system architecture
- [ ] Finalise initial evaluation metrics
- [ ] Set up the data pipeline skeleton

---

*This project is being developed as part of an AI/ML internship at Cynaris Solutions.*