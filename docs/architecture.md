# Clinical Note Summarisation Pipeline – System Architecture

## 1. Overview

This document describes the proposed architecture for the clinical note summarisation pipeline developed as part of the Cynaris AI/ML internship project.

The system is designed to process doctor consultation transcripts, extract relevant clinical information and generate structured patient-record summaries.

The proposed solution combines traditional Natural Language Processing (NLP), clinical Named Entity Recognition (NER), Large Language Models (LLMs) and structured output validation.

## 2. System Objectives

The system aims to:

- Process unstructured consultation transcripts.
- Identify symptoms, diagnoses, medications and follow-up instructions.
- Recognise clinical context, including negation and uncertainty.
- Generate structured JSON outputs.
- Produce concise clinical summary paragraphs.
- Validate generated information against a predefined schema.
- Evaluate extraction and summarisation performance using test data.

## 3. Proposed System Architecture

The pipeline consists of seven main stages.

### Stage 1: Input

The system accepts a doctor consultation transcript in plain text format.

Example:

"Patient presents with fever and sore throat for three days. No breathing difficulty. Diagnosis is upper respiratory tract infection. Prescribe paracetamol 500 mg three times daily for five days. Follow up after five days."

### Stage 2: Text Preprocessing

The transcript is cleaned and prepared for processing.

Tasks include:
- Removing unnecessary whitespace.
- Normalising text formatting.
- Segmenting text into sentences.
- Preparing text for clinical entity extraction.

The original transcript should also be retained for reference and validation.

### Stage 3: Clinical Entity Extraction

The system identifies relevant clinical information using NLP and NER techniques.

Target information includes:

- Symptoms
- Diagnoses
- Medication names
- Dosage
- Frequency
- Duration
- Follow-up instructions

spaCy will provide the foundational NLP pipeline and custom rule-based matching. scispaCy will be evaluated for biomedical entity recognition.

### Stage 4: Clinical Context Detection

The system examines the context surrounding extracted entities.

Particular attention will be given to:

- Negation: "Patient denies fever."
- Uncertainty: "Possible respiratory infection."
- Historical references: "History of asthma."
- Current findings: "Patient currently reports a cough."

medspaCy will be evaluated for clinical context detection.

This stage is important because identifying a medical term without understanding its context can produce misleading clinical information.

### Stage 5: Structured Information Extraction and LLM Processing

The identified clinical information will be organised into a predefined structured format.

An LLM will be evaluated for contextual interpretation and generation of concise clinical summaries.

The LLM must use the original transcript as its source and must not invent missing diagnoses, medication instructions or clinical findings.

The LLM provider and model will be selected after evaluating available options.

### Stage 6: Output Validation

Pydantic will be used to validate the structured output.

Validation will check:

- Required JSON fields.
- Correct data types.
- Consistent handling of missing information.
- Medication field structure.
- Follow-up field structure.

Validation of the JSON structure does not independently establish clinical accuracy. Extracted values must also be checked against the source transcript.

### Stage 7: Final Output

The system will produce two outputs:

1. Structured JSON containing diagnosis, medication and follow-up information.
2. A concise clinical summary paragraph.

## 4. Proposed Data Schema

The initial output structure is:

```json
{
  "diagnosis": [],
  "medications": [
    {
      "name": null,
      "dosage": null,
      "frequency": null,
      "duration": null
    }
  ],
  "follow_up": {
    "instructions": null,
    "timeframe": null
  },
  "clinical_summary": ""
}
```

The schema will be refined after reviewing the original Cynaris labelled samples, if they become accessible.

Missing information will be represented consistently rather than inferred.

## 5. Technology Stack

| Component | Proposed technology |
|---|---|
| Programming language | Python 3.12 |
| NLP framework | spaCy |
| Clinical NLP | medspaCy |
| Biomedical NLP | scispaCy |
| LLM integration | To be finalised |
| Data processing | pandas, NumPy |
| Schema validation | Pydantic |
| Evaluation | scikit-learn and custom metrics |
| Testing | pytest |
| Version control | Git and GitHub |

## 6. Data Management

The project will use synthetic consultation transcripts because the original Cynaris data packs are currently inaccessible.

Three synthetic datasets will be developed:

- Symptom terminology dataset.
- Consultation test-case dataset.
- Labelled examples containing expected structured outputs.

The synthetic datasets will be used for development and preliminary evaluation. They will not be represented as official Cynaris test data.

If the original company datasets become available, their structure and requirements will be reviewed before integration.

No real patient data will be used.

## 7. Evaluation Strategy

The system will be evaluated using 30 synthetic consultation test cases.

### Entity Extraction

- Precision
- Recall
- F1-score

### Structured Output

- Diagnosis field accuracy.
- Medication field accuracy.
- Follow-up field accuracy.
- JSON schema validity.

### Clinical Summary

- Factual consistency.
- Completeness.
- Hallucination rate.
- Omission rate.
- Preservation of negation and uncertainty.
- Readability.

The test cases will be kept separate from development examples to reduce evaluation bias.

## 8. Limitations and Safety Considerations

The proposed pipeline is a clinical documentation support system, not an autonomous diagnostic or prescribing system.

Important limitations include:

- Synthetic data may not represent the full complexity of real clinical conversations.
- Rule-based extraction may struggle with unfamiliar terminology and varied sentence structures.
- LLM-generated summaries may contain hallucinations or omissions.
- Structured validation cannot guarantee clinical correctness.
- Human review would be necessary before using generated documentation in actual clinical records.

## 9. Development Roadmap

| Phase | Planned work |
|---|---|
| Week 1 | Research, architecture and environment setup |
| Week 2 | Synthetic data preparation and preprocessing |
| Week 3 | Initial clinical entity extraction |
| Week 4 | Clinical context and negation detection |
| Week 5 | Structured information extraction |
| Week 6 | LLM integration |
| Week 7 | Summary generation |
| Week 8 | JSON validation |
| Week 9 | Pipeline integration |
| Week 10 | Evaluation and error analysis |
| Week 11 | Improvements and testing |
| Week 12 | Documentation and final GitHub submission |

## 10. Current Status

- [x] Initial GitHub repository setup.
- [x] Python environment setup.
- [x] Initial dependency installation.
- [x] Research into clinical NLP and NER.
- [x] Research into LLM summarisation.
- [x] Research into datasets and evaluation.
- [ ] Final architecture review.
- [ ] Synthetic dataset development.
- [ ] Pipeline implementation.