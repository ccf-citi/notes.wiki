## Examples

 - [Simple Oncoprint & Lollipop](https://www.cbioportal.org/results/oncoprint?Action=Submit&RPPA_SCORE_THRESHOLD=2.0&Z_SCORE_THRESHOLD=2.0&cancer_study_list=msk_impact_2017&case_set_id=msk_impact_2017_cnaseq&data_priority=0&gene_list=ERBB2&geneset_list=%20&genetic_profile_ids_PROFILE_COPY_NUMBER_ALTERATION=msk_impact_2017_cna&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=msk_impact_2017_mutations&profileFilter=0&tab_index=tab_visualize)
   - ```ERBB2```
 - [Study Page & Oncoprint 2](https://www.cbioportal.org/study/summary?id=msk_impact_2017)
   - Show Study page, select Lung Adenocarcinoma, then query genes
   - See pattern between different events and mutation count
   - More filtering
   - ```EGFR ERBB2 MET RET ROS1 ALK KRAS NRAS NF1 BRAF MAP2K1```
 - [Oncoprint 3 & Patient View](https://www.cbioportal.org/results/oncoprint?genetic_profile_ids_PROFILE_MUTATION_EXTENDED=ucec_tcga_pub_mutations&genetic_profile_ids_PROFILE_COPY_NUMBER_ALTERATION=ucec_tcga_pub_gistic&cancer_study_list=ucec_tcga_pub&Z_SCORE_THRESHOLD=2.0&RPPA_SCORE_THRESHOLD=2.0&data_priority=0&profileFilter=0&case_set_id=ucec_tcga_pub_cnaseq&gene_list=KRAS%2520NRAS&geneset_list=%20&tab_index=tab_visualize&Action=Submit)
   - TCGA Endomentrial Nature - `KRAS NRAS`
   - These are at same place in pathway -> don't need separate mutations
   - There is one case with both -> continue to Patient View
   - In Patient View, explain some features and then touch on clonal hypothesis
 - [TCGA Ovarian Firehose Legacy](https://www.cbioportal.org/results/plots?Action=Submit&RPPA_SCORE_THRESHOLD=2.0&Z_SCORE_THRESHOLD=2.0&cancer_study_list=ov_tcga&case_set_id=ov_tcga_cnaseq&data_priority=0&gene_list=PIK3CA%2520TP53&geneset_list=%20&genetic_profile_ids_PROFILE_COPY_NUMBER_ALTERATION=ov_tcga_gistic&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=ov_tcga_mutations&plots_coloring_selection=%7B%22colorByMutationType%22%3A%22true%22%2C%22colorByCopyNumber%22%3A%22false%22%7D&plots_horz_selection=%7B%22selectedGeneOption%22%3A5290%2C%22dataType%22%3A%22COPY_NUMBER_ALTERATION%22%2C%22selectedDataSourceOption%22%3A%22linear_CNA%22%2C%22mutationCountBy%22%3A%22MutationType%22%2C%22logScale%22%3A%22true%22%7D&plots_vert_selection=%7B%22selectedGeneOption%22%3A-2%2C%22dataType%22%3A%22MRNA_EXPRESSION%22%2C%22selectedDataSourceOption%22%3A%22rna_seq_v2_mrna%22%2C%22logScale%22%3A%22true%22%7D&profileFilter=0&tab_index=tab_visualize)
   - Show Plots tab
   - Relationships between mutation, CNV, mRNA, protein all in the same place
 - [Comparisons & Survival](https://www.cbioportal.org/study/summary?id=tmb_mskcc_2018)
   - Create comparison groups using mutation
   - Group bottom 3 quartiles and compare against top quartile