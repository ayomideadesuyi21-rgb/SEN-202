# SIM — Security Incident Mapping
SEN202 Weekend 1 Dev Assignment (01/07/26) — Dr. O. O. Ajayi

A mini web platform allowing students/villa mates, staff, and landlords to report campus security incidents (theft, assault, rape, murder, etc.), track their status, and alert campus security in real time.

## Repository Contents
- `/docs/Google_Form_Questionnaire.md` — full Google Form question design (3 audience branches: students, staff, landlords) + 15 AI-generated sample responses
- `/docs/SRS_SIM.docx` — Software Requirements Specification (functional & non-functional requirements, architecture, interfaces)
- `/diagrams/ishikawa_fishbone.svg` — Ishikawa (Fishbone) root-cause analysis of underreporting/slow response
- `/diagrams/use_case_diagram.svg` — Use Case diagram covering all actors and system interactions
- `/website/index.html` — mini web interface (single file: HTML/CSS/JS, blue & white theme) demonstrating: incident reporting (named/anonymous), SOS alert, incident list, and admin/security dashboard

## Running the website
Open `website/index.html` directly in any browser — no build step or server required. Data is stored in-memory in the browser for demo purposes.

## Next Steps (for a real deployment)
- Replace in-memory JS state with a backend API + database
- Add real authentication and geolocation/map integration
- Connect SOS alerts to actual security/police notification channels
