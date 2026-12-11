# Bidnora — proposed AWS architecture

Bidnora is designed on AWS so large submissions are processed securely, sensitive bid documents stay isolated per tender, and every finding can be traced back to its source page.

## Request flow

1. Submissions
2. Amazon S3
3. Textract
4. SageMaker AI
5. OpenSearch
6. DynamoDB
7. Reviewer
8. Bedrock summary

## Services

### Amazon Textract

**Role:** Read scanned and digital documents

Extracts text, tables, forms and signatures from scanned certificates, schedules and pricing pages so they can be searched and checked.

### Amazon SageMaker AI

**Role:** Classify requirements and documents

Hosts NLP models that identify requirement types, classify supporting documents and score evidence matches, evaluated on reviewer-confirmed examples.

### Amazon OpenSearch Service

**Role:** Retrieve evidence passages

Indexes every page of every submission so requirements can be matched to the passages that support them, with page references preserved.

### Amazon S3

**Role:** Store tender documents

Holds tender documents and submissions encrypted at rest, versioned and separated per tender with strict access policies.

### AWS Lambda

**Role:** Run the review pipeline

Coordinates extraction, classification, retrieval and flagging for each submission as it is uploaded.

### Amazon DynamoDB

**Role:** Keep findings and the review trail

Stores requirements, findings, reviewer decisions and audit events for fast retrieval and export.

### Amazon Bedrock

**Role:** Draft review summaries

Drafts plain-language summaries of confirmed findings for evaluation reports, grounded in the documents and edited by an officer.

## Principles

- **Sealed by tender** — Each tender's documents are isolated, with access limited to its review team.
- **Traceable to the page** — Every finding links to the passage it came from.
- **Nothing is overwritten** — Original submissions are versioned and never altered.

## Safeguards

- **Officials decide** — Eligibility and award decisions stay with procurement officials and committees.
- **Source on every flag** — Each finding shows the page and passage it is based on, so reviewers can verify it.
- **Flags, not verdicts** — Similarity and conflict flags prompt examination; they do not imply wrongdoing.
- **Confidential handling** — Bid documents are encrypted, access-controlled and logged throughout.

## MVP scope

We start with a live or recently closed tender. Bidnora extracts the requirements, maps each submission, and your reviewers confirm every finding — producing a review annex you can compare with your current process.

- Tender requirement extraction
- Submission evidence mapping
- Missing, expired and conflict flags
- Reviewer sign-off workflow
- Exportable review annex
