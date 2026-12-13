# Intelligent Filtering of Auto-Entrepreneur Activity Suggestions

An NLP-based system designed to help review activity suggestions submitted to Algeria's National Agency for Auto-Entrepreneurs by identifying duplicates, potentially ineligible activities, and submissions requiring human review.

## Problem

The agency receives a large volume of proposals for activities to be added to the official list of authorized businesses. The report describes more than **15,000 submitted suggestions**, with manual review made difficult by duplicate proposals and activities that are not eligible for the auto-entrepreneur framework.

## Objective

Build an intelligent workflow that compares each new proposal against:

- Existing authorized activities, to detect redundancy.
- Rejected or forbidden activities, to identify potentially ineligible proposals.

The system combines text preprocessing, domain classification, vector similarity, fuzzy matching, and a human review interface.

## Text preprocessing

The solution handles both French and Arabic.

### General workflow

1. Identify text columns dynamically.
2. Detect language using character-based regular expressions.
3. Apply language-specific normalization.
4. Store the normalized text and detected language.

### French

- Lowercase text.
- Remove punctuation and digits.
- Tokenize with NLTK.
- Remove French stop words.
- Apply Snowball stemming.

### Arabic

- Remove diacritics using `strip_tashkeel`.
- Remove elongation using `strip_tatweel`.
- Normalize character variants.
- Remove non-Arabic characters.
- Tokenize using whitespace splitting.

## Domain organization

Activities are organized into seven domains using activity-code prefixes:

| Prefix | Domain |
|---|---|
| 01 | Conseil, Expertise et formation |
| 02 | Services numériques et des activités connexes |
| 03 | Services à la personne |
| 04 | Prestations à domicile |
| 05 | Services de loisirs et de récréation |
| 06 | Services aux entreprises |
| 07 | Services culturels, de communication et d’audiovisuel |

A domain-classification step is also used to detect proposals whose selected field does not match the activity. Such proposals can be reassigned to a more appropriate domain and processed again.

## Similarity and validation pipeline

The system builds domain-level statistics and representations from existing activities:

- Number of activities per domain.
- Average activity-name length.
- Most common words.
- TF-IDF representations.
- Precomputed multilingual BERT embeddings.

New proposals are checked using:

1. **Structural validation:** activity-name length and word-overlap checks against domain statistics.
2. **TF-IDF similarity:** cosine similarity between TF-IDF vectors.
3. **Fuzzy matching:** detects close wording, spelling variations, and minor typos.
4. **Semantic similarity:** cosine similarity between multilingual BERT embeddings.

The combined similarity score uses the weights documented in the report:

| Metric | Weight |
|---|---:|
| TF-IDF | 30% |
| Fuzzy matching | 30% |
| Semantic similarity | 40% |

Comparisons are performed in batches and within the same domain to reduce unnecessary comparisons and improve relevance. BERT embeddings are computed in batches of 64.

The report describes a combined-score threshold of 0.7 for flagging proposals for review and semantic similarity above 0.85 as a strong match. Strong matches are checked against existing or forbidden activities to determine whether they indicate redundancy or a potentially ineligible proposal.

## Output

The processing pipeline produces a result table containing:

- Proposal identifier and activity details.
- Status (`rejected` or `to_review`).
- Rejection reason, when applicable.
- Matching activities and similarity scores.

The system is intended to assist reviewers; the web interface supports human acceptance or rejection rather than treating model output as an unquestionable final decision.

## Web application

The report describes a full-stack interface:

- **Backend:** Django
- **Frontend:** React
- **Database:** SQLite

Users can inspect activities classified as redundant, declined, or requiring review, and accept or reject them individually or in bulk.

### Project layout described in the report

```text
hackathon/
├── backend/       # Django backend
└── frontend/      # React frontend
    ├── public/
    └── src/
```

## Setup

The report lists Python 3, Django 4, SQLite, and npm as prerequisites.

### Backend

```bash
cd backend/hackathon
python -m venv venv
source venv/bin/activate
# Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### Frontend

```bash
cd frontend
npm install
npm start
```

The report gives `http://localhost:3000/` as the frontend address.

### Tests

```bash
# From the backend project directory
python manage.py test

# From the frontend directory
npm test
```

The report also mentions importing the CSV dataset supplied with the project archive.

## Limitations and future improvements

The report identifies limited local GPU resources and processing time as constraints. The complete model was not fully integrated with the website for real-time filtering at the time of writing.

Suggested improvements include connecting the model directly to the interface and agency dashboard, requiring a meaningful activity description, providing immediate duplicate warnings during submission, and collecting clearer information about the applicant's business registration status.

## Technologies

- Python, Django, SQLite
- React, JavaScript, npm
- NLP for French and Arabic
- NLTK
- TF-IDF and cosine similarity
- Fuzzy string matching
- Multilingual BERT embeddings
- Web scraping and CSV/Excel data preparation
