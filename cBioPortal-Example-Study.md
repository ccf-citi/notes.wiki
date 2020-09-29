This page serves to document an effort to create an example dataset to explore the cBioPortal file formats and options.

## Goals

 - [x] trial PatientId scheme
 - [x] create patients with multiple samples
   - [x] some samples with multiple cancer types (metastasis)
   - [x] some samples with same cancer types (recurrence)
 - [x] add timeline events for these samples
   - [x] explore existing event_types
   - [ ] test custom existing event_types

## File Formats Used

 - [x] Cancer Study
 - [x] Cancer Type
 - [x] Clinical Data
 - [x] Discrete Copy Number Data
 - [x] Continuous Copy Number Data
 - [x] Segmented Data
 - [x] Expression Data
 - [x] Mutation Data
 - [ ] Fusion Data
 - [ ] Methylation Data
 - [ ] Protein level Data
 - [x] Case Lists
 - [x] Timeline Data
 - [ ] GISTIC 2.0 Data
 - [ ] Mutsig Data
 - [X] Gene Panel Data
 - [ ] Gene Set Data
 - [x] Study Tags file
 - [ ] Generic Assay
 - [ ] Resource Data

## Files

### Study

The study file is a `meta` file that describes the study. Most of these fields are just descriptors for the study but others are more important. The `type_of_cancer` field is critical. For this study, I elected to follow the instructions for a pan-cancer study and use `mixed`.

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

I am also keeping the patient `data` field quite simple. I am sticking an `NA` value in for the `DFS_MONTHS` column; I am not sure that it will work as a stand in.

```
#Patient Identifier	Overall Survival Status	Overall Survival (Months)	Disease Free Status	Disease Free (Months)
#Patient identifier	Overall survival status	Overall survival in months since diagnosis	Disease free status	Disease free in months since treatment
#STRING	STRING	NUMBER	STRING	NUMBER
#1	1	1	1	1
PATIENT_ID	OS_STATUS	OS_MONTHS	DFS_STATUS	DFS_MONTHS
CCF-P000001	1:DECEASED	20.00	1:Recurred/Progressed	NA
CCF-P000002	0:LIVING	32.00	0:DiseaseFree	32.00
CCF-P000003	0:LIVING	32.00	1:Recurred/Progressed	NA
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

### Case Lists

Along with the standard case lists, I have created a few custom case lists for different purposes.

```
Latest Samples        This list includes the latest sample for each patient.
Primary Samples       This list includes samples with primary sample type.
Recurrent Samples     This list includes samples with recurrent sample type.
Metastatic Samples    This list includes samples with metastasis sample type.
```

### Copy Number Data

For both discrete and continuous copy number `data` files I am filling in junk values, though somewhat meaningful in the patient-sample context.

```
Hugo_Symbol	Entrez_Gene_Id	CCF-P000001-D01-S202001	CCF-P000001-D01-S202002CCF-P000001-D02-S202103	CCF-P000001-D02-S202104	CCF-P000002-DO1-S202001	CCF-P000002-DO2-S202202	CCF-P000002-DO3-S202303	CCF-P000002-DO2-S202304	CCF-P000003-DO1-S202001
ACAP3	116983	-1	-1	-1	-1	0	0	0	0	0
AGRN	375790	-2	-2	-1	-2	0	0	0	0	0
ATAD3A	55210	0	0	1	2	0	0	0	0	0
ATAD3B	83858	2	2	2	2	0	0	0	0	0
ATAD3C	219293	1	2	1	2	0	0	0	0	0
ERCC5	2073	0	0	0	0	0	0	0	0	0
ACPP	55	1	2	1	1	0	0	0	0	0
BAAT	570	1	1	0	0	0	0	0	0	0
CAD	790	-2	-2	-1	-1	0	0	0	0	0
DWS	1858	0	0	0	-1	0	0	0	0	0
F2R	2149	2	2	2	2	0	0	0	0	0
```

```
Hugo_Symbol	Entrez_Gene_Id	CCF-P000001-D01-S202001	CCF-P000001-D01-S202002CCF-P000001-D02-S202103	CCF-P000001-D02-S202104	CCF-P000002-DO1-S202001	CCF-P000002-DO2-S202202	CCF-P000002-DO3-S202303	CCF-P000002-DO2-S202304	CCF-P000003-DO1-S202001
ACAP3	116983	-1.005	-1.550	-1.021	1.010	-1.045	-1.397	1.142	-1.061	1.091
AGRN	375790	-1.003	-1.440	-1.009	1.378	1.003	-1.005	-1.038	1.322	1.432
ATAD3A	55210	-1.397	1.142	-1.061	1.091	-1.003	-1.440	-1.009	1.378	1.008
ATAD3B	83858	1.142	-1.061	1.091	-1.003	-1.005	-1.550	-1.021	-1.061	1.091
ATAD3C	219293	-1.009	1.378	1.003	-1.005	-1.038	1.322	1.142	-1.061	1.091
ERCC5	2073	1.322	1.142	-1.061	1.091	-1.549	-1.003	-1.005	-1.550	-1.021
ACPP	55	1.142	-1.061	1.091	-1.003	-1.005	1.378	1.003	-1.005	1.333
BAAT	570	1.091	-1.003	-1.440	1.322	1.142	-1.061	-1.061	1.091	-1.003
CAD	790	-1.005	-1.550	-1.021	1.378	1.003	-1.005	-1.038	1.322	1.142
DWS	1858	-1.061	1.091	-1.549	-1.003	-1.005	-1.038	1.322	1.432	1.333
F2R	2149	-1.003	-1.440	-1.440	1.322	1.142	-1.440	-1.009	1.378	1.667
```

### Segmented Data

I am following the format (and taking some values) from an example [file](http://software.broadinstitute.org/software/igv/sites/cancerinformatics.org.igv/files/linked_files/example.seg) from the Broad Institute. I have attempted to fill in values that would make sense based on sample type. I have inflated the `seq.mean` values so that they are more prominent on the plot.

```
ID	chrom	loc.start	loc.end	num.mark	seg.mean
CCF-P000001-D01-S202001	1	17977404	25455928	4786	-1.0199
CCF-P000001-D01-S202001	2	97533310	114078485	9547	1.1781
CCF-P000001-D01-S202001	3	28898587	32076990	2394	-1.1954
CCF-P000001-D01-S202001	3	68831448	72311406	2699	1.2297
CCF-P000001-D01-S202001	4	70294883	91653472	13304	1.0783
CCF-P000001-D01-S202001	5	27563236	57357403	16698	-1.1638
CCF-P000001-D01-S202001	8	79812790	106754469	16184	1.0741
CCF-P000001-D01-S202001	9	23766617	33482015	7207	-1.2714
CCF-P000001-D01-S202001	10	61035488	66976282	4068	1.0901
CCF-P000001-D01-S202001	12	31321504	34122207	1908	1.1229
CCF-P000001-D01-S202001	16	33555968	52733146	5647	1.1211
CCF-P000001-D01-S202001	17	31567456	36676552	2569	1.0084
CCF-P000001-D01-S202001	21	43798095	45750979	1085	-1.0302
CCF-P000001-D01-S202001	24	19484450	22063159	1048	1.7124
CCF-P000001-D01-S202002	1	51598	76187	14	-1.7116
CCF-P000001-D01-S202002	1	17977404	25455928	4786	-1.0199
CCF-P000001-D01-S202002	2	97533310	114078485	9547	1.1781
CCF-P000001-D01-S202002	3	28898587	32076990	2394	-1.1954
CCF-P000001-D01-S202002	3	68831448	72311406	2699	1.2297
CCF-P000001-D01-S202002	4	70294883	91653472	13304	1.0783
CCF-P000001-D01-S202002	4	172616946	173224503	401	-1.097
CCF-P000001-D01-S202002	5	27563236	57357403	16698	-1.1638
CCF-P000001-D01-S202002	6	79095953	100762505	13808	-1.073
CCF-P000001-D01-S202002	9	23766617	33482015	7207	-1.2714
CCF-P000001-D01-S202002	11	79645334	82914796	2464	1.2888
CCF-P000001-D01-S202002	12	31321504	34122207	1908	1.1229
CCF-P000001-D01-S202002	16	33555968	52733146	5647	1.1211
CCF-P000001-D01-S202002	17	31567456	36676552	2569	1.0084
CCF-P000001-D01-S202002	18	69792807	71503839	1301	-1.2334
CCF-P000001-D01-S202002	21	43798095	45750979	1085	-1.0302
CCF-P000001-D01-S202002	24	19484450	22063159	1048	1.7124
CCF-P000001-D02-S202103	1	150857287	151034091	196	1.2403
CCF-P000001-D02-S202103	4	176891366	177837548	663	-1.0844
CCF-P000001-D02-S202103	8	40559756	51194564	3784	1.0534
CCF-P000001-D02-S202103	15	24114681	28310380	2356	1.0148
CCF-P000001-D02-S202103	20	41094943	52112692	7885	1.1946
CCF-P000001-D02-S202104	1	150857287	151034091	196	1.2403
CCF-P000001-D02-S202104	4	176891366	177837548	663	-1.0844
CCF-P000001-D02-S202104	8	40559756	51194564	3784	1.0534
CCF-P000001-D02-S202104	15	24114681	28310380	2356	1.0148
CCF-P000001-D02-S202104	20	41094943	52112692	7885	1.1946
CCF-P000002-DO1-S202001	3	131289614	151811322	12873	-1.2465
CCF-P000002-DO1-S202001	4	181855813	185839021	2954	-1.088
CCF-P000002-DO1-S202001	9	33485748	43488398	3519	-1.2163
CCF-P000002-DO1-S202001	13	17924949	18671635	373	1.0891
CCF-P000002-DO2-S202202	2	87409129	97385822	1973	1.1377
CCF-P000002-DO2-S202202	11	79645334	82914796	2464	1.2888
CCF-P000002-DO2-S202202	19	48372109	48432805	32	1.9485
CCF-P000002-DO2-S202202	23	31765695	34866699	2302	-1.701
CCF-P000002-DO2-S202202	23	150047213	154582692	2439	-1.2148
CCF-P000002-DO3-S202303	11	79645334	82914796	2464	1.2888
CCF-P000002-DO3-S202303	19	48372109	48432805	32	1.9485
CCF-P000002-DO3-S202303	23	150047213	154582692	2439	-1.2148
CCF-P000002-DO2-S202304	11	79645334	82914796	2464	1.2888
CCF-P000002-DO2-S202304	19	48372109	48432805	32	1.9485
CCF-P000003-DO1-S202001	5	21488253	24110860	1496	-1.0514
CCF-P000003-DO1-S202001	6	51012198	54039026	2241	1.0301
CCF-P000003-DO1-S202001	8	12325492	14553939	2036	-1.0383
CCF-P000003-DO1-S202001	15	82706096	82706129	2	-3.7381
CCF-P000003-DO1-S202001	22	17264865	19897231	1638	-1.1215
```

I have noticed something strange with the CNA plots. It seems that some of the CNA variants are lost or misrepresented. 

[CNA Table](https://imgur.com/pQb42Km)

### Expression Data

```
Hugo_Symbol	Entrez_Gene_Id	CCF-P000001-D01-S202001	CCF-P000001-D01-S202002	CCF-P000001-D02-S202103	CCF-P000001-D02-S202104	CCF-P000002-DO1-S202001	CCF-P000002-DO2-S202202	CCF-P000002-DO3-S202303	CCF-P000002-DO2-S202304	CCF-P000003-DO1-S202001
CREB3L1	90993	1.4345	0.89075	2.25925	0.43775	-0.63725	2.58	-0.7075	0.16675	1.18425
RPS11	6205	0.765	0.716	0.417125	0.115	0.492875	-0.525	-0.169	0.396	0.50475
PNMA1	9240	0.526	0.13175	0.325	0.75775	0.94325	0.64175	-0.06425	0.026	0.53325
MMP2	4313	1.506	0.957833333333333	2.2855	-0.0893333333333333	-1.23316666666667	1.5915	-1.39	0.444	-0.011
ZHX3	23051	0.0433333333333333	-0.0436666666666667	0.4205	0.251	-1.3315	0.0598333333333333	-0.9	-0.233	1.1145
ERCC5	2073	-0.10725	-0.2385	0.00725	0.03525	0.791	-0.17725	-0.1365	-0.56675	0.46675
```

```
Hugo_Symbol	Entrez_Gene_Id	CCF-P000001-D01-S202001	CCF-P000001-D01-S202002	CCF-P000001-D02-S202103	CCF-P000001-D02-S202104	CCF-P000002-DO1-S202001	CCF-P000002-DO2-S202202	CCF-P000002-DO3-S202303	CCF-P000002-DO2-S202304	CCF-P000003-DO1-S202001
RPS11	6205	0.7393	0.6377	0.0183	-0.6079	0.1753	-1.9344	-1.1965	-0.0255	0.1999
PNMA1	9240	0.7850	0.1426	0.4575	1.1627	1.4650	0.9737	-0.1768	-0.0298	0.7969
MMP2	4313	1.1741	0.6180	1.9648	-0.4444	-1.6048	1.2608	-1.7705	-0.6180	0.2377
ZHX3	23051	0.5584	0.3784	1.3386	0.9880	-2.2858	0.5925	-1.4086	-1.7875	0.0888
ERCC5	2073	-0.2735	-0.5412	-0.0399	0.0172	1.5587	-0.4162	-0.3331	-1.2107	0.8973
```

### Mutation Data

```
Hugo_Symbol     Entrez_Gene_Id  Center  NCBI_Build      Chromosome      Start_Position  End_Position    Strand  Variant_Classification  Variant_Type    Reference_Allele        Tumor_Seq_Allele1       Tumor_Seq_Allele2       dbSNP_RS        dbSNP_Val_Status        Tumor_Sample_Barcode    Matched_Norm_Sample_Barcode     Match_Norm_Seq_Allele1  Match_Norm_Seq_Allele2  Tumor_Validation_Allele1        Tumor_Validation_Allele2        Match_Norm_Validation_Allele1   Match_Norm_Validation_Allele2   Verification_Status     Validation_Status       Mutation_Status Sequencing_Phase        Sequence_Source Validation_Method       Score   BAM_File        Sequencer       HGVSp_Short     t_alt_count     t_ref_count     n_alt_count     n_ref_count
TP53            CCF     GRCh37  17      7578253 7578253 0       Missense_Mutation       SNP     C       C       A                       CCF-P000001-D01-S202001                                                                                                                                         p.G199V
```

### Timeline Data

I got a chance to play around with some of the many Timeline options. There are a number of solid standard options; dataset designers can also add custom columns to any row. Though these custom columns do not show on the plot, they do appear in the hover pop-up.

```
PATIENT_ID	START_DATE	STOP_DATE	EVENT_TYPE	SPECIMEN_REFERENCE_NUMBER	SPECIMEN_SITE	SPECIMEN_TYPE	SOURCE
CCF-P000001	0		SPECIMEN	CCF-P000001-D01-S202001	A	Tissue	Cleveland
CCF-P000001	200		SPECIMEN	CCF-P000001-D01-S202002	A	Tissue	Cleveland
CCF-P000001	400		SPECIMEN	CCF-P000001-D02-S202103	B	Blood	Florida
CCF-P000001	600		SPECIMEN	CCF-P000001-D02-S202104	B	Blood	Florida
```

```
PATIENT_ID	START_DATE	STOP_DATE	EVENT_TYPE	STATUS	SOURCE
CCF-P000001	125		STATUS	Complete Response	Cleveland
CCF-P000001	355		STATUS	Complete Response	Cleveland
```

```
PATIENT_ID	START_DATE	STOP_DATE	EVENT_TYPE	TREATMENT_TYPE	SUBTYPE	AGENT
CCF-P000001	50	120	TREATMENT	Medical Therapy	Immunotherapy	anti-CTLA-4
CCF-P000001	250	310	TREATMENT	Medical Therapy	Immunotherapy	anti-PD-1
CCF-P000001	450	510	TREATMENT	Medical Therapy	Immunotherapy	anti-PD-1
```

### Gene Panel

There are a number of ways to add gene panel information. The most comprehensive, I believe, is the importing a gene panel; for this reason, I will move forward down this avenue.

I followed these [instructions](https://docs.cbioportal.org/5.1-data-loading/data-loading/import-gene-panels) to import and update a gene panel. For some reason, the permissions for the update script are set to `644`. To run this script, one must change the permissions to `755`.
