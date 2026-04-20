# Resume Tailor

An AI-powered resume tailoring tool that reads any resume and rewrites it to match a specific job description — without ever mixing up your experience or fabricating details.

## What it does

- Upload your resume (PDF, DOCX, or plain text)
- Paste a job description and company details
- The AI reads your actual background and rewrites your resume to surface the most relevant experience for that specific role
- Download the result as a PDF or copy as plain text

## How to use

### Inside Claude.ai (free, no API key needed)
1. Open the conversation where this tool was built
2. Download `resume_tailor.html`
3. Open the file in your browser
4. It runs using your Claude Pro subscription — no extra cost

### Standalone (requires Anthropic API key)
1. Download `resume_tailor.html`
2. Open in any browser (double-click)
3. Enter your API key from [console.anthropic.com](https://console.anthropic.com)
4. Use normally — costs roughly $0.07 per resume generation

## Features

- **Two-step extraction** — profile is extracted first, then tailored separately (prevents fact mixing)
- **PDF native reading** — PDFs are sent directly to Claude as documents (all pages read, no page loss)
- **Reverse-chronological order enforced** — experience never gets reordered
- **No fact contamination** — bullets stay with their correct company, no metrics reassigned
- **Custom instructions** — override anything before generating (tone, which roles to include, wording fixes)
- **Education and certification recovery** — automatic second-pass if extraction misses them
- **PDF download** — built with jsPDF, no print dialog needed
- **Works on any resume** — not hardcoded to any one person

## Tech stack

Single HTML file — no build step, no dependencies to install, no framework.

- Vanilla HTML / CSS / JavaScript
- [jsPDF](https://github.com/parallax/jsPDF) for PDF generation
- [PDF.js](https://mozilla.github.io/pdf.js/) for DOCX fallback parsing
- [mammoth.js](https://github.com/mwilliamson/mammoth.js) for DOCX text extraction
- Anthropic Claude API (`claude-sonnet-4-20250514`) for extraction and tailoring

## File structure

```
resume_tailor.html   ← the entire application (single file)
README.md
```

## API key security

The API key is stored in `sessionStorage` only — it persists while the browser tab is open and disappears when you close it. It is never saved to disk, never logged, and only sent to `api.anthropic.com`.

## Built by

Prince K Thomas — [LinkedIn](https://linkedin.com/in/princekalathilparampil) · [Portfolio](https://loving-hide-b72.notion.site/Product-Management-Portfolio-2c30b4033e9e80458a02e80692078d87)
