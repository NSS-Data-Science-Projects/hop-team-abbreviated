# Mini Project: Nashville Referral Analysis (Abbreviated)

### Overview

In this assignment, you will analyze healthcare referral patterns in the Nashville area using SQL. You will focus on how Primary Care Physicians (PCPs) refer patients to hospitals and identify key trends in the data.

## Datasets Provided
The data for this project can be downloaded as a postgres backup from https://drive.google.com/file/d/1AqwuVf2DM7a-w8VM9wIX_p4nzOEUbQLM/view?usp=drive_link

**PostgreSQL Database:** Contains four main tables:  
   - `hop_team`:  Referral transactions between providers
   - `nppes`: Provider metadata
   - `nucc`: Taxonomy grouping, classification, and specialization
   - `zip_cbsa`: Zip Code/CBSA crosswalk

## Project Focus
To narrow the scope of the analysis, apply the following filters:
- For each provider, identify their primary taxonomy code. In the NPPES data, this is the taxonomy code whose corresponding taxonomy switch column is marked with 'Y'.
- For the referring providers, filter to Primary Care Physicians (PCPs) only: You can look for classifications of "Family Medicine", "Internal Medicine", "Pediatrics", and "General Practice"
- For the receiving providers, filter to hospitals.
- Only referrals in the Nashville CBSA.  
- To avoid incidental or low-volume referrals, look for significant referral relationships, meaning `transaction_count >= 50` and `avg_day_wait < 50`.

### Step 1. Create an Analytical Dataset
Create a materialized view that joins the necessary tables and applies the project filters:
- Primary taxonomy for each provider
- PCP specialties for referring providers
- Hospitals for receiving providers
- Nashville CBSA
- Significant referral relationships

This dataset will serve as the foundation for your analysis.

### Step 2: Answer the Following Questions Using your Dataset

Write queries and briefly interpret results (2–3 sentences each):

1. Top Referrers
* Who are the top 10 PCPs by total referrals?
* Which hospitals do they send patients to most often?

2. Vanderbilt vs Competitors
* Find PCPs who:
    - Send few or no referrals to Vanderbilt
    - But send many to other hospitals

3. Specialty Patterns
* Aggregate referrals by PCP specialty
* Which specialties send the most referrals overall?
* Which send the least to Vanderbilt?

4. Simple Network Insight 
Identify:
* The top 3 hospitals by incoming referrals
* For each, list their top referring PCPs

Do certain PCPs “cluster” around specific hospitals?

### Step 3: Basic Visualization

Create 1–2 simple charts in R, or Python that you think are effective at displaying your findings from Step 2. 

### Step 4: Short Write-Up
Create a write-up of your findings.
* Which providers or specialties are biggest opportunities for Vanderbilt?
* What patterns stand out in referrals?
* Provide one recommendation based on the data to Vanderbilt.