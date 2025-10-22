# MedPT Sample Dataset (10k)

This dataset contains a **sample of 10,000 entries** from the MedPT corpus, a large-scale Brazilian Portuguese medical question answering dataset.
The sample is intended for research, testing, and exploratory analysis.

## Overview

**Source:**
Data were collected from **Doctoralia Brasil**, an online platform where patients ask health-related questions and receive verified answers from licensed healthcare professionals.
All user questions are anonymous, ensuring that no personal or identifiable information is included.

**Language:** Brazilian Portuguese
**Number of samples:** 10,000
**Data type:** Real patient–doctor interactions
**Purpose:** Research and development of natural language processing (NLP) models for medical question answering, classification, and dialogue understanding.

## Data Structure

Each row represents a question–answer pair with the following columns:

| Column            | Description                                                                                                                                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **id**            | Numeric identifier for each sample.                                                                                                                                                                             |
| **question**      | The patient’s original inquiry in Portuguese, often describing symptoms, treatments, or general health concerns.                                                                                                |
| **answer**        | The response provided by a verified healthcare professional, containing clinical guidance or recommendations.                                                                                                   |
| **profession**    | The specialization or professional title of the doctor who answered (e.g., Orthopedist, Psychologist, Gynecologist). Some entries may contain multiple titles.                                                  |
| **topic**         | The main health topic discussed in the question (e.g., “Artrite Gotosa”, “Capsulite adesiva”, “Ansiedade”).                                                                                                     |
| **question_type** | A synthetic label that categorizes the question’s intent into one of seven classes: Diagnosis, Treatment, Anatomy and Physiology, Epidemiology, Healthy Lifestyle, Choosing Healthcare Professionals, or Other. |

## Data Processing

* Data were collected through a custom web-scraping pipeline from Doctoralia Brasil.
* Only verified doctors’ answers were included.
* Texts were cleaned to remove HTML tags, URLs, special characters, and duplicates.
* No personal data or identifying information was stored.
* The `question_type` column was generated using a large language model (gpt-oss-120b) through a structured classification process.

## Ethical Notice

This dataset is intended **exclusively for research purposes**.
It must **not** be used to provide medical advice or clinical diagnosis.
Models trained with this data should function only as assistive tools and never replace the judgment of a qualified healthcare professional.
