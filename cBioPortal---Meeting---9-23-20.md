PatientId Discussion
 - Likely < 1 million patients so can stick to 6 digits
 - Id should start with letter (P) so that leading zeros are not lost

```
        P100001-D03-S202406-ATE1
         /       |      |      \
    patient  diagnosis  |       \
    1000001   third     |        \
                       /       analysis
                    sample      tempus   
                   year 2024     first
                    sixth

```

Consent
 - two levels of consent: somatic and germline
 - currently cBioPortal only includes de-identified data
   - cannot include MRN (EDV-ID?)

Pipeline
 - As new patients are acquired and samples are taken, rows are populated and pushed into a staging database
 - MRN may not be totally unique but the EVD-ID is unique
 - PatientId and EVD-ID should be 1:1 mapping
 - Special Case:
   - Reference lab do not have MRN or EVD-ID
   - How to know if they don't have an PatientId
     - Last name, DOB, etc. will identify
 - May want to add location or institution as a field in the Patient table
 - Can fill in other fields later
 - OncoTree
   - We want to use OncoTree codes and go as deep as possible
   - First, manually map between path report and OncoTree code
   - As things progress, use prior mappings to inform later ones
 - RedCap
   - secure interface for Pathology to annotate samples
   - not planning to implement this just yet

*Caris is whole genome, RNA-seq for all samples