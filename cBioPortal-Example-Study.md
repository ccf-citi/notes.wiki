This page serves to document an effort to create an example dataset to explore the cBioPortal file formats and options.

## Goals

 - trial PatientId scheme
 - create patients with multiple samples
   - some samples with multiple cancer types (metastasis)
   - some samples with same cancer types (recurrence)
 - add timeline events for these samples
   - explore all existing event_types
   - test custom existing event_types

## Files

### Study

The study file is a `meta` file that describes the studies. Most of these fields are just descriptors for the study but others are more important. The `type_of_cancer` field is critical. For this study, I elected to follow the instructions for a pan-cancer study and use `mixed`.

```
type_of_cancer: mixed
cancer_study_identifier: example_study
name: Example Study 09/2020
description: An example of a cancer study created to explore data file formats and options.
citation: Author-Journal-Year
pmid: 31011208
groups: PUBLIC;EXAMPLE;
short_name: EXAMPLE
add_global_case_list: true
tags_file: study_tags.yml
reference_genome: hg19
```

### Cancer Type

There is a pair of `meta` and `data` files for dealing with the cancer types for a study. I will be keeping the boilerplate `meta` file but I am making some changes to the `data` file.

I am creating two new types of cancer classifications, each with a subtype. This is in an effort to play with hierarchies of cancer types (think OncoTree). It is very much subject to change.

```
type-a  Type A Cancer   type a,first    coral   tissue
type-a-subtype-1        Type A SubType 1 Cancer type a subtype 1        darkorange      type-a
type-a-subtype-2        Type A SubType 2 Cancer type a subtype 2        deeppink        type-a
type-b  Type B Cancer   type b,second   navy    tissue
type-b-subtype-1        Type B SubType 1 Cancer type b subtype 1        dodgerblue      type-b
type-b-subtype-2        Type B SubType 2 Cancer type b subtype 2        steelblue       type-b
```

### Clinical

I have left the patient and sample `meta` fields alone.

I am also keeping the patient `data` field quite simple. There are 8 patients so far, though I may not need them all to demonstrate what I need. I am sticking an `NA` value in for the `DFS_MONTHS` column; I am not sure that it will work as a stand in.

```
#Patient Identifier     Overall Survival Status Overall Survival (Months)       Disease Free Status     Disease Free (Months)
#Patient identifier     Overall survival status Overall survival in months since diagnosis      Disease free status     Disease free in months since treatment
#STRING STRING  NUMBER  STRING  NUMBER
#1      1       1       1       1
PATIENT_ID      OS_STATUS       OS_MONTHS       DFS_STATUS      DFS_MONTHS
CCF-P000001     1:DECEASED      20.00   1:Recurred/Progressed   NA
CCF-P000002     1:DECEASED      30.00   1:Recurred/Progressed   NA
CCF-P000003     1:DECEASED      35.00   1:Recurred/Progressed   NA
CCF-P000004     1:DECEASED      35.00   1:Recurred/Progressed   NA
CCF-P000005     0:LIVING        12.00   0:DiseaseFree   12.00
CCF-P000006     0:LIVING        19.00   0:DiseaseFree   19.00
CCF-P000007     0:LIVING        32.00   0:DiseaseFree   32.00
CCF-P000008     0:LIVING        32.00   1:Recurred/Progressed   NA
```

With the sample `data` file, I am starting to get creative. I am using the PatientId and SampleId scheme that we have talked about with the Pathology Team. For Cancer Type, I am using the top-level types that I defined earlier. I am also introducing new codes in the OncoTree column; we'll see how that goes. I am taking a swing at Sample Type with three possible values: `primary`, `recurrence`, and `metastasis`. I would like to see how this affects the colors in the patient view. Finally, I have introduced a custom column called Diagnosis Order that will encode the order in which the diagnosis was made; this is the `DXX` part of the SampleId. It may not be necessary but it fits well in this table.

```
#Patient Identifier     Sample Identifier       Cancer Type     OncoTree Code   Sample Type     Diagnosis Order
#Patient identifier     Sample identifier       Type of Cancer  MSKCC OncoTree Code     Type of Sample  The order of the cancer diagnosis
#STRING STRING  STRING  STRING  STRING  NUMBER
#1      1       1       1       1       1
PATIENT_ID      SAMPLE_ID       CANCER_TYPE     ONCOTREE        SAMPLE_TYPE     DIAGNOSIS_ORDER
CCF-P000001     CCF-P000001-D01-S202001 type_a  onco_a1 primary 1
CCF-P000001     CCF-P000001-D01-S202002 type_a  onco_a1 recurrence      1
CCF-P000001     CCF-P000001-D02-S202103 type_b  onco_b2 metastasis      2
CCF-P000001     CCF-P000001-D02-S202104 type_b  onco_b2 recurrence      2
CCF-P000002     CCF-P000002-DO1-S202001 type_a  onco_a2 primary 1
CCF-P000002     CCF-P000002-DO2-S202202 type_a  onco_a1 primary 1
CCF-P000002     CCF-P000002-DO3-S202303 type_b  onco_b1 metastasis      3
CCF-P000002     CCF-P000002-DO2-S202304 type_a  onco_a1 recurrence      2
CCF-P000003     CCF-P000003-DO1-S202001 type_a  onco_a1 primary 1
```

