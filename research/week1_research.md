# Week 1 Research Notes

## Research 1: Clinical NLP and Named Entity Recognition

### 1. Objective

The objective of this research was to investigate NLP frameworks and tools that could support the extraction of clinical information from unstructured doctor consultation transcripts.

The investigation focused on spaCy, medspaCy and scispaCy, with particular attention to their capabilities in clinical Named Entity Recognition (NER), contextual analysis and biomedical terminology processing.

### 2. spaCy

spaCy is an open-source Python NLP framework that provides text processing pipelines, tokenisation, linguistic analysis and named entity recognition.

An important feature for this project is its EntityRuler component, which supports rule-based entity extraction using predefined phrase and token patterns.

This could be useful for identifying recurring clinical terms, medication names, dosage expressions and other structured information.

**Potential application:** Implementing a rule-based baseline for extracting clinical entities from consultation transcripts.

**Limitation:** General-purpose NLP models may not recognise all clinical terminology or interpret medical context accurately.

Reference: https://spacy.io/usage/rule-based-matching

### 3. medspaCy

medspaCy is a clinical NLP library built on spaCy. It provides tools for processing clinical text, including sentence segmentation, section detection and contextual analysis.

Its implementation of the ConText algorithm is particularly relevant because it supports the identification of contextual attributes such as negation and uncertainty.

For example, the statements "patient has fever" and "patient denies fever" contain the same clinical entity but communicate different meanings.

**Potential application:** Detecting negated, uncertain or otherwise contextually modified clinical findings to reduce incorrect information extraction.

**Limitation:** Context detection does not independently identify and extract every required clinical entity. It needs to work alongside an entity extraction component.

Reference: https://github.com/medspacy/medspacy

### 4. scispaCy

scispaCy is a collection of spaCy models and tools designed for biomedical, scientific and clinical text processing.

It provides specialised biomedical language models and entity recognition models that may help identify medical terminology.

**Potential application:** Evaluating biomedical NER models for extracting diagnoses, symptoms and other medical terminology.

**Limitation:** Biomedical entity recognition does not automatically provide all the structured fields required by this project, such as medication frequency, dosage and follow-up instructions.

Reference: https://allenai.github.io/scispacy/

### 5. Comparative Analysis

| Technology | Relevant capability | Proposed role |
|---|---|---|
| spaCy | NLP pipelines and rule-based entity matching | Text processing and custom extraction rules |
| medspaCy | Clinical context and negation detection | Contextual interpretation |
| scispaCy | Biomedical entity recognition | Biomedical terminology extraction |

### 6. Preliminary Technical Recommendation

A hybrid clinical NLP approach appears suitable for this project.

spaCy can provide the foundational NLP pipeline and custom entity-matching rules. medspaCy can support clinical context detection, particularly negation and uncertainty. scispaCy can be evaluated to determine whether biomedical language models improve entity extraction.

The final combination will be selected following implementation and evaluation against the project's 30 test consultation notes.

### 7. Key Research Takeaway

Clinical entity extraction requires more than identifying medical terms. The system must also preserve the context in which those terms appear.

In particular, negation, uncertainty and historical references must be considered to prevent clinically misleading structured outputs.






## Research 2: Large Language Models for Clinical Note Summarisation

### 1. Objective

The objective of this research was to investigate the application of Large Language Models (LLMs) to clinical note summarisation, with particular attention to factual accuracy, completeness, hallucinations and evaluation methods.

### 2. Research Paper 1: Adapted Large Language Models Can Outperform Medical Experts in Clinical Text Summarization (2024)

**Publication:** Nature Medicine (2024).

This study investigated the performance of eight adapted LLMs across four clinical summarisation tasks, including doctor–patient dialogue summarisation.

The researchers evaluated generated summaries using computational metrics and a clinical reader study involving ten physicians. Their results indicated that the best-adapted models produced summaries considered equivalent to medical experts in 45% of cases and superior in 36% of cases.

**Key finding:** Adapting models to specific clinical summarisation tasks can improve their performance. However, model performance varies across tasks and evaluation methods.

**Relevance to this project:** This research supports investigating task-specific LLM prompting and adaptation rather than assuming that a general-purpose language model will automatically produce accurate clinical summaries.

Reference: https://www.nature.com/articles/s41591-024-02855-5

### 3. Research Paper 2: Expert Evaluation of Large Language Models for Clinical Dialogue Summarization (2025)

**Publication:** Scientific Reports (2025).

This study compared five language models for clinical dialogue summarisation using automated evaluation metrics and clinician assessments.

The researchers found differences between model rankings depending on the evaluation method. In particular, ROUGE scores did not reliably represent the clinical quality of generated summaries.

**Key finding:** Automated text-overlap metrics alone are insufficient to assess clinical summarisation quality. Human evaluation provides important information about factual consistency, coherence, fluency and clinical usefulness.

**Relevance to this project:** Evaluation should consider whether the generated summary preserves the clinical meaning of the original transcript, rather than simply measuring similarity between two pieces of text.

Reference: https://www.nature.com/articles/s41598-024-84850-x

### 4. Research Paper 3: A Framework to Assess Clinical Safety and Hallucination Rates of LLMs for Medical Text Summarisation (2025)

**Publication:** npj Digital Medicine (2025).

This study proposed a framework for evaluating the safety of LLM-generated clinical documentation. The researchers assessed 450 consultation transcript–note pairs, involving 12,999 clinician-annotated note sentences.

They reported a hallucination rate of 1.47% and an omission rate of 3.45%. Their analysis also classified errors according to their potential clinical impact.

**Key finding:** Both hallucinations and omissions can compromise clinical documentation. Errors involving negation and unsupported clinical instructions are particularly important to identify.

**Relevance to this project:** The proposed system should prioritise factual consistency and completeness. Every generated clinical statement should be supported by the source transcript.

Reference: https://www.nature.com/articles/s41746-025-01670-7

### 5. Identified Technical Challenges

The research identified several challenges relevant to the proposed system:

- **Hallucinations:** The model may introduce clinical information that is not present in the original transcript.
- **Omissions:** Important information, such as medication instructions or follow-up recommendations, may be excluded.
- **Negation errors:** Negative clinical findings may be incorrectly represented as positive findings.
- **Incorrect specificity:** The model may generate details such as dosage or duration when these were not provided.
- **Evaluation limitations:** Text-overlap metrics may not adequately measure clinical accuracy or factual consistency.

### 6. Proposed Approach for This Project

Based on the research, the proposed pipeline will separate structured clinical information extraction from summary generation.

The NLP component will identify diagnoses, medications and follow-up instructions. An LLM will then generate a concise summary using the source transcript and extracted information as grounding references.

The generated output will be checked against a predefined schema. Missing information should remain unspecified rather than being inferred or invented.

### 7. Proposed Evaluation Strategy

The summarisation component will be evaluated using:

1. Factual consistency with the original transcript.
2. Completeness of relevant clinical information.
3. Hallucination and omission detection.
4. Correct preservation of negation and uncertainty.
5. Accuracy of medication and follow-up details.
6. Readability and conciseness.

ROUGE may be used as a supplementary metric, but it will not be treated as a substitute for factual or clinical evaluation.

### 8. Key Research Takeaway

LLMs can produce fluent and useful clinical summaries, but fluency does not guarantee factual accuracy.

For this project, the priority should be to develop a grounded summarisation pipeline that preserves the meaning of the original consultation, avoids unsupported information and allows generated outputs to be systematically evaluated.






## Research 3: Clinical Datasets and Evaluation Benchmarks

### 1. Objective

The objective of this research was to identify suitable datasets and evaluation approaches for developing and testing a clinical note summarisation pipeline.

The investigation focused on datasets containing synthetic doctor–patient conversations, corresponding clinical notes and structured healthcare records.

An important project constraint is that no real patient data will be used during development or testing.

### 2. Dataset 1: MTS-Dialog

MTS-Dialog is a collection of approximately 1,700 doctor–patient conversations and their corresponding clinical notes.

The dataset was developed for research into clinical note generation from doctor–patient encounters.

It provides examples of conversational clinical input paired with written clinical documentation.

**Potential application:** Testing clinical entity extraction, information preservation and summarisation using consultation dialogues and reference notes.

**Advantages:**
- Contains doctor–patient conversations.
- Includes corresponding clinical notes.
- Designed for clinical note generation research.
- Released under Creative Commons Attribution 4.0 (CC BY 4.0).

**Limitation:** The dataset is not necessarily representative of every type of clinical consultation or documentation style.

Reference: https://github.com/abachaa/MTS-Dialog

### 3. Dataset 2: ACI-Bench

ACI-Bench (Ambient Clinical Intelligence Benchmark) is a dataset designed to support research into automatic clinical note generation from doctor–patient conversations.

It includes full consultation conversations and their associated clinical notes, with training, validation and test partitions.

**Potential application:** Evaluating whether a summarisation system can preserve important clinical information from longer consultation dialogues.

**Advantages:**
- Provides dialogue and corresponding clinical documentation.
- Includes predefined dataset partitions.
- Specifically developed for clinical note generation benchmarking.
- Released under Creative Commons Attribution 4.0 (CC BY 4.0).

**Limitation:** The dataset has a relatively limited number of encounters and may not represent all clinical specialties or real-world consultation styles.

Reference: https://github.com/wyim/aci-bench

Research paper: https://www.nature.com/articles/s41597-023-02487-3

### 4. Dataset 3: Synthea

Synthea is an open-source synthetic patient population generator that produces synthetic healthcare records.

It supports multiple healthcare data formats, including FHIR, C-CDA and CSV.

The generated records are useful for investigating structured healthcare information and testing data-processing pipelines.

**Potential application:** Supplementary testing of structured healthcare data handling and output formats.

**Advantages:**
- Generates synthetic patient records.
- No real patient information is required.
- Supports standardised healthcare data formats.

**Limitation:** Its structured records are not equivalent to natural doctor–patient consultation transcripts. Therefore, it is less directly suitable for evaluating conversational summarisation.

Reference: https://synthetichealth.github.io/downloads.html

### 5. Dataset Comparison

| Dataset | Primary content | Suitability |
|---|---|---|
| MTS-Dialog | Doctor–patient conversations and notes | High |
| ACI-Bench | Full consultation dialogues and notes | High |
| Synthea | Synthetic structured healthcare records | Supplementary |

### 6. Proposed Dataset Strategy

MTS-Dialog and ACI-Bench are the most relevant candidates for this project because they contain consultation conversations and corresponding clinical documentation.

The proposed approach is to:

1. Review the dataset structure and documentation.
2. Verify the applicable licence and permitted uses.
3. Inspect sample records for relevant clinical information.
4. Identify whether diagnosis, medication and follow-up information can be reliably annotated.
5. Prepare or select a separate set of 30 test consultation notes.
6. Create manually verified reference outputs for evaluating the pipeline.

The 30-note acceptance test set will remain separate from examples used for development and prompt tuning.

No real patient data will be introduced into the project.

### 7. Proposed Evaluation Framework

The extraction component will be evaluated using:

- Precision, recall and F1-score for relevant clinical entities.
- Field-level accuracy for diagnoses, medications and follow-up instructions.
- Medication detail accuracy, including dosage, frequency and duration.
- Negation and uncertainty handling.
- JSON schema validity.

The summarisation component will be assessed using:

- Factual consistency with the original transcript.
- Completeness of clinically relevant information.
- Hallucination and omission rates.
- Preservation of medication and follow-up details.
- Readability and conciseness.

### 8. Key Research Takeaway

A suitable evaluation dataset must reflect the actual input and output requirements of the project.

Datasets containing doctor–patient conversations and corresponding clinical notes are more appropriate for evaluating this pipeline than structured patient records alone.

A separate, manually verified test set of 30 consultation notes will allow the final implementation to be assessed against consistent reference outputs.