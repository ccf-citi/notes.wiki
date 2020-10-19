## Examples

 - [Simple Oncoprint & Lollipop](https://www.cbioportal.org/results/oncoprint?Action=Submit&RPPA_SCORE_THRESHOLD=2.0&Z_SCORE_THRESHOLD=2.0&cancer_study_list=msk_impact_2017&case_set_id=msk_impact_2017_cnaseq&data_priority=0&gene_list=ERBB2&geneset_list=%20&genetic_profile_ids_PROFILE_COPY_NUMBER_ALTERATION=msk_impact_2017_cna&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=msk_impact_2017_mutations&profileFilter=0&tab_index=tab_visualize)
   - ```ERBB2```
 - [Study Page & Oncoprint 2](https://www.cbioportal.org/study/summary?id=msk_impact_2017)
   - Show Study page, select Lung Adenocarcinoma, then query genes
   - See pattern between different events and mutation count
   - More filtering
   - ```EGFR ERBB2 MET RET ROS1 ALK KRAS NRAS NF1 BRAF MAP2K1```
 - [Oncoprint 3 & Patient View](https://www.cbioportal.org/study/summary?id=msk_impact_2017)
   - TCGA Endomentrial Nature - `KRAS NRAS`
   - These are at same place in pathway -> don't need separate mutations
   - There is one case with both -> continue to Patient View
   - In Patient View, explain some features and then touch on clonal hypothesis
 - [Patient View 2](https://www.cbioportal.org/results/oncoprint?genetic_profile_ids_PROFILE_MUTATION_EXTENDED=ucec_tcga_pub_mutations&genetic_profile_ids_PROFILE_COPY_NUMBER_ALTERATION=ucec_tcga_pub_gistic&cancer_study_list=ucec_tcga_pub&Z_SCORE_THRESHOLD=2.0&RPPA_SCORE_THRESHOLD=2.0&data_priority=0&profileFilter=0&case_set_id=ucec_tcga_pub_cnaseq&gene_list=KRAS%2520NRAS&geneset_list=%20&tab_index=tab_visualize&Action=Submit)
   - UCSF Glioma
   - Pick patients 
 - 