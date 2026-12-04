# Automated AI Job Search & Cover Letter Agent (n8n)

An end-to-end automated job search assistant built with **n8n** and **Google Gemini**, specifically tailored for the **German job market**. This workflow automatically fetches German and remote job postings, filters them by role and German cities, evaluates them against your resume, generates a tailored cover letter in German or English, converts it to a formatted PDF, and emails you the ready-to-send application.

---

## Overview & Target Market

This workflow is specifically designed for job seekers targeting the **German labor market** (including all major German tech and business hubs). It natively handles bilingual German/English job hunting by reading your German resume (`Lebenslauf`), English CV, and additional certificates/references (`Anlagen`). Based on the language of the job posting, the AI automatically generates either a formal German **Anschreiben** or an English **Cover Letter**.

---

## Workflow Architecture

```text
Schedule Trigger ──▶ Read Existing Jobs ('Jobagent_Log')
       │
       ▼
Extract Local PDFs (Lebenslauf_Deutsch.pdf, CV_English.pdf, Anlagen.pdf)
       │
       ▼
Fetch Job Listings (Arbeitnow API & Himalayas API)
       │
       ▼
Merge & Filter Jobs (Role, German Cities, Seniority) ──▶ Limit (Max 500) ──▶ Loop Over Items
                                                                                 │
                                                                 ┌───────────────┴───────────────┐
                                                                 ▼                               ▼
                                                        [Already Processed]                 [New Job]
                                                                 │                               │
                                                                 ▼                               ▼
                                                           Skip to Next                  Buffer (25s) ──▶ AI Match Scoring (Gemini)
                                                                                                         │
                                                                                         ┌───────────────┴───────────────┐
                                                                                         ▼                               ▼
                                                                                  [Score < 75]                    [Score >= 75]
                                                                                         │                               │
                                                                                         ▼                               ▼
                                                                          Log to 'Jobsscore under 75'     Buffer (8s) ──▶ Generate Cover Letter (DE/EN)
                                                                                                                         │
                                                                                                                         ▼
                                                                                                          Convert HTML to PDF (Gotenberg)
                                                                                                                         │
                                                                                                                         ▼
                                                                                                          Save Locally & Send Email Notification
                                                                                                                         │
                                                                                                                         ▼
                                                                                                          Log to 'Jobscore over 75'
```

---

## How It Works

### 1. Scheduled Data Collection & Deduplication
* Runs automatically on a defined hourly schedule.
* Reads previously processed job URLs from Google Sheets to ensure each job is only evaluated once.
* Extracts text from your local PDF documents (German *Lebenslauf*, English *CV*, and *Anlagen*/certificates).
* Fetches new job listings from the **Arbeitnow API** and **Himalayas API**.

### 2. Smart Filtering (German Market Focus)
* **Role Filter:** Matches project/product management, agile/scrum, consulting, operations, business analyst, and engineering management roles (in both English and German).
* **Location Filter:** Targets Germany (`Deutschland` / `Germany`) and over 40 major German cities (e.g., Munich, Berlin, Hamburg, Frankfurt, Cologne, Stuttgart, Düsseldorf).
* **Exclusions:** Automatically filters out senior/executive positions (`Senior`, `Lead`, `Principal`, `Head of`, `Director`, `VP`) as well as student/intern roles (`Intern`, `Praktikum`, `Werkstudent`).

### 3. AI Match Scoring (Google Gemini)
* Compares each new job description against your German resume and assigns a match score from **0 to 100**.
* Designed with a relocation-friendly rule: never deducts points for location or commuting distance within Germany.
* Jobs scoring below **75** are logged in Google Sheets (`Jobsscore under 75`) and skipped.

### 4. Tailored Cover Letter & PDF Generation
* For jobs scoring **75 or higher**, Google Gemini analyzes your German resume, English CV, and additional certificates to write a tailored 1-page cover letter (*Anschreiben* in German or *Cover Letter* in English, matching the job posting's language).
* Converts the cover letter into clean HTML and renders an A4 PDF via **Gotenberg**.
* Saves the PDF locally as `/files/Anschreiben/Anschreiben_<CompanyName>.pdf`, sends you an email with the match summary and attached PDF, and logs the application in Google Sheets (`Jobscore over 75`).

---

## Prerequisites

To run this workflow in your own n8n instance, you will need:
* **n8n** (Self-hosted or Cloud, with local file system access enabled for reading/writing PDFs)
* **Google Gemini API key**
* **Google Sheets account** (with OAuth2 credentials configured in n8n)
* **SMTP credentials** for sending email notifications
* **Gotenberg** (Docker container running locally or remotely for HTML-to-PDF conversion)

---

## Setup Instructions

### 1. Import the Workflow
1. Download the workflow JSON file from this repository.
2. In n8n, create a new workflow, click the menu (`...`) in the top right, and select **Import from File**.

### 2. Prepare Local Files
Place your three PDF documents in your n8n local files directory (`/files/`) using these exact filenames:
* `/files/Lebenslauf_Deutsch.pdf`
* `/files/CV_English.pdf`
* `/files/Anlagen.pdf`

Create an output directory for generated cover letters:
* `/files/Anschreiben/`

### 3. Configure Google Sheets
1. Create a Google Sheet named `Jobagent_Log` with two tabs:
   * `Jobsscore under 75`
   * `Jobscore over 75`
2. Add the following column headers to both tabs (matching the workflow's mapping):
   ```text
   job_id | dato | firma | job_titel | by | match_score | url | status | begrundelse
   ```
3. Select your Google Sheet document in the four Google Sheets nodes.

### 4. Configure Credentials & Endpoints
* Add your **Google Gemini API** credentials to the two Gemini Chat Model nodes.
* Update the sender and recipient email addresses and select your **SMTP** credentials in the `Send an Email` node.
* Verify that the `Create PDF` HTTP Request node points to your Gotenberg instance URL (default: `http://localhost:3000/forms/chromium/convert/html`).
* **Note:** Check the API URLs in the `Get job post from Arbeitnow` (e.g., `https://arbeitnow.com`) and `Get job post from Himalayas` (e.g., `https://himalayas.app`) nodes to ensure full endpoint paths are active.

### 5. Customize Search Filters
* Open the `Filter` node to adjust the regex keywords for job titles, target German cities, and excluded seniority levels to fit your profile.

---

## Tech Stack

* **Workflow Automation:** n8n
* **AI / LLM:** Google Gemini (`gemini-3.5-flash-lite`)
* **Job Sources:** Arbeitnow API & Himalayas API
* **PDF Generation:** Gotenberg (HTML to PDF)
* **Database & Logging:** Google Sheets
* **Notifications:** SMTP Email

---

## Security & Privacy

* **No Hardcoded Secrets:** All API keys, OAuth credentials, and SMTP details have been stripped from the exported JSON template and are managed via n8n's credential store.
* **Local Document Processing:** Resumes, certificates, and generated cover letters are processed locally on the host machine and are excluded from this repository.
