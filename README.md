# Automated AI Job Search & Cover Letter Agent (n8n)

An end-to-end automated job search assistant built with **n8n** and **Google Gemini**. This workflow automatically fetches remote and German job postings, filters them by role and location, evaluates them against your resume, generates a tailored cover letter in German or English, converts it to a formatted PDF, and emails you the ready-to-send application.

## Workflow Architecture

```mermaid
flowchart TD
    A([Schedule Trigger]) --> B[Read Google Sheets Log]
    B --> C[Extract Local CVs & Certificates]
    C --> D1[Fetch Arbeitnow API]
    C --> D2[Fetch Himalayas API]
    D1 & D2 --> E[Merge & Filter Jobs]
    E --> F[Loop Over New Jobs]
    F --> G{Already Processed?}
    G -- Yes --> F
    G -- No --> H[AI Match Scoring<br/>Google Gemini]
    H --> I{Score >= 75?}
    I -- No --> J[Log to 'Under 75' Sheet]
    J --> F
    I -- Yes --> K[Generate Tailored Cover Letter<br/>DE / EN via Gemini]
    K --> L[Convert HTML to PDF<br/>Gotenberg]
    L --> M[Save PDF Locally & Send Email]
    M --> N[Log to 'Over 75' Sheet]
    N --> F
```

## How It Works

1. **Scheduled Data Collection & Deduplication**
   - Runs automatically on a schedule.
   - Checks a **Google Sheet** log of previously evaluated jobs to prevent duplicate processing.
   - Extracts text from your local resume files (German `Lebenslauf`, English `CV`, and additional certificates/references).
   - Fetches new job listings from the **Arbeitnow API** and **Himalayas API**.

2. **Smart Filtering**
   - Filters job titles for relevant project/product management, consulting, operations, and agile roles.
   - Filters locations for Germany (including major German cities) and remote roles.
   - Excludes senior/executive/student roles based on title keywords.

3. **AI Match Scoring (Google Gemini)**
   - Compares each new job description against your resume and assigns a match score from `0` to `100`.
   - Jobs scoring **below 75** are logged in Google Sheets (`Jobsscore under 75`) and skipped.

4. **Tailored Cover Letter & PDF Generation**
   - For jobs scoring **75 or higher**, Google Gemini writes a tailored cover letter (*Anschreiben* in German or *Cover Letter* in English depending on the job posting's language).
   - Renders the cover letter into clean HTML and converts it into a formatted A4 PDF via **Gotenberg**.
   - Saves the PDF locally, logs the match in Google Sheets (`Jobscore over 75`), and sends you an email with the job details, AI reasoning, and the attached PDF.

## Prerequisites

To run this workflow in your own n8n instance, you will need:
- **n8n** (Self-hosted or Cloud, with local file system access enabled for reading/writing PDFs)
- **Google Gemini API** key
- **Google Sheets** account (with OAuth2 credentials configured in n8n)
- **SMTP** credentials for sending email notifications
- **Gotenberg** (Docker container running locally or remotely for HTML-to-PDF conversion)

## Setup Instructions

1. **Import the Workflow**
   - Download `jobsuche-agent.json` from this repository.
   - In n8n, create a new workflow, click the menu (`...`) in the top right, and select **Import from File**.

2. **Prepare Local Files**
   - Place your PDF documents in your n8n local files directory (`/files/`):
     - `/files/Lebenslauf_Deutsch.pdf`
     - `/files/CV_English.pdf`
     - `/files/Anlagen.pdf`
   - Create an output folder for generated cover letters: `/files/Anschreiben/`.

3. **Configure Google Sheets**
   - Create a Google Sheet named `Jobagent_Log` with two tabs: `Jobsscore under 75` and `Jobscore over 75`.
   - Add the following column headers to both tabs: `job_id`, `dato`, `firma`, `job_titel`, `by`, `match_score`, `url`, `status`, `begrundelse`.
   - Connect your Google Sheet in the four **Google Sheets** nodes.

4. **Configure Credentials & Endpoints**
   - Add your **Google Gemini API** credentials to the two Gemini Chat Model nodes.
   - Update the sender and recipient email addresses and select your **SMTP** credentials in the **Send an Email** node.
   - Verify the **Create PDF** HTTP Request node points to your Gotenberg instance URL (default: `http://localhost:3000/forms/chromium/convert/html`).

5. **Customize Search Filters**
   - Open the **Filter** node to adjust the regex keywords for job titles, target cities, and excluded seniority levels to match your profile.

## Tech Stack
- **Workflow Automation:** n8n
- **AI / LLM:** Google Gemini (`gemini-3.5-flash-lite`)
- **Job Sources:** Arbeitnow API & Himalayas API
- **PDF Generation:** Gotenberg (HTML to PDF)
- **Database & Logging:** Google Sheets
- **Notifications:** SMTP Email

## Security & Privacy
- **No Hardcoded Secrets:** All API keys, OAuth credentials, and SMTP details are managed via n8n's built-in credential store and removed from the exported JSON template.
- **Local Document Processing:** Resumes and generated cover letters are processed locally on the host machine and are excluded from this repository.    
