Aircraft Fleet Report — PostgreSQL & Python

A Python script developed in Visual Studio Code that connects to a PostgreSQL database, queries aircraft fleet details across four relational tables, formats the results into two color-coded HTML tables (European vs. non-European owners), and delivers the report via SMTP.

Overview & Features

1. Database Integration (PostgreSQL): Connects to a relational database containing four tables (AIRCRAFT, MODEL, COMPANIES, and COUNTRY_CODES).
2. Fleet Data Extraction: Joins all four tables to retrieve:  
	• TAIL_NUMBER  
	• MODEL_NUMBER  
	• MODEL_DESCRIPTION  
	• OWNER_COMPANY_NAME  
	• COMPANY_COUNTRY_CODE  
	• COMPANY_COUNTRY_NAME  
3. HTML Email Composition: Builds an email containing two separate tables:  
	• Table 1 — European Companies: Lists aircraft owned by companies based in Europe, highlighting EU countries (SDF_COC_003 = 'T') with a light-blue row background and non-EU European countries (SDF_COC_003 = 'F') with a light-red row background.  
	• Table 2 — Non-European Companies: Lists aircraft owned by companies outside Europe.
4. SMTP Delivery: Sends the formatted HTML email via SMTP (compatible with Gmail, Outlook, Mailtrap Sandbox, or any standard SMTP provider).

COUNTRY_CODES.SDF_COC_002 — Identifies world region (used to separate European vs. non-European countries)  
COUNTRY_CODES.SDF_COC_003 — Identifies EU membership (T = EU, F = Non-EU)
