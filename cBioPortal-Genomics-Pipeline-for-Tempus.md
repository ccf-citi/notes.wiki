This serves to document the work done to setup the genomics pipeline for the cBioPortal instance at CCF.

## Mutation

The mutation data comes in from Tempus in a VCF format. cBioPortal consumes this data as a MAF-like format. Therefore, there must be some transformation from VCF to MAF. Thankfully, there is an open source tool in place called [vcf2maf](https://github.com/mskcc/vcf2maf) that does just that.

### vcf2maf

The tool is open source and located on Github [here](https://github.com/mskcc/vcf2maf).

Installation instructions are as follows.
```
export VCF2MAF_URL=`curl -sL https://api.github.com/repos/mskcc/vcf2maf/releases | grep -m1 tarball_url | cut -d\" -f4`
curl -L -o mskcc-vcf2maf.tar.gz $VCF2MAF_URL; tar -zxf mskcc-vcf2maf.tar.gz; cd mskcc-vcf2maf-*
perl vcf2maf.pl --man
```

There are some dependencies to install for this script to work. I need `samtools`, `tabix`, and `ensemble-vep`. I have downloaded the GRCh38 and GRCh37 genomes.
```
conda install -c bioconda samtools tabix ensemble-vep
vep_install --AUTO cf --SPECIES homo_sapiens --ASSEMBLY GRCh38 --CACHEDIR $HOME/.vep
vep_install --AUTO cf --SPECIES homo_sapiens --ASSEMBLY GRCh37 --CACHEDIR $HOME/.vep
```
_Downloading a genome for cache takes a while (~40 mins)._

After I got everything set up, I was still having issues getting the positive control test to run.
```
$ perl vcf2maf.pl --input-vcf tests/test.vcf --output-maf tests/test.vep.maf
dyld: Library not loaded: @rpath/libcrypto.1.0.0.dylib
ERROR: Provided --ref-fasta is missing or empty: /Users/petrids/.vep/homo_sapiens/95_GRCh37/Homo_sapiens.GRCh37.75.dna.primary_assembly.fa.gz
```

I went back and installed an older version of samtools. That seemed to fix the problem with `dyld`.
```
conda install -qy -c conda-forge -c bioconda -c defaults samtools==1.9
```

Then I used this [issue](https://github.com/mskcc/vcf2maf/issues/257) to fix my arguments for the script.
```
perl vcf2maf.pl --input-vcf tests/test.vcf --output-maf tests/test.vep.maf --ref-fasta ~/.vep/homo_sapiens/101_GRCh37/Homo_sapiens.GRCh37.75.dna.primary_assembly.fa.gz --ncbi-build=GRCh37.75
```
This solved the "bad FASTA" issue. Yet, there was still an issue locating a VEP script.

I found the `vep` script in the conda path manually and plugged that in.
```
perl vcf2maf.pl --input-vcf tests/test.vcf --output-maf tests/test.vep.maf --ref-fasta ~/.vep/homo_sapiens/101_GRCh37/Homo_sapiens.GRCh37.75.dna.primary_assembly.fa.gz --ncbi-build=GRCh37.75 --vep-path /Users/petrids/opt/anaconda3/envs/genomics/bin
```

Still, there was an error and the script exits.

```
MSG: ERROR: No cache found for homo_sapiens, version 101, assembly GRCh37.75
```

I switched the reference FASTA to `GRCh38` as well as the NCBI build and the script succeeded. However, there were some warnings about mismatches with reference alleles.

```
$ perl vcf2maf.pl --input-vcf tests/test.vcf --output-maf tests/test.vep.maf --ref-fasta /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz --ncbi-build=GRCh38 --vep-path /Users/petrids/opt/anaconda3/envs/genomics/bin
WARNING: Reference allele TA at 1:11290178 doesn't match TG (flanking bps: TTGG) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele TG at 1:15557977 doesn't match CT (flanking bps: CCTC) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele G at 1:146728217 doesn't match T (flanking bps: CTC) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele G at 2:220439700 doesn't match T (flanking bps: GTG) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele GCCCACCTGTCAGCGCCAGGGGA at 3:52437426 doesn't match ATTCCCCCCAGAACCCCTTTCTG (flanking bps: GATTCCCCCCAGAACCCCTTTCTGG) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele GTGGGTGA at 3:52437701 doesn't match CTATGGGA (flanking bps: ACTATGGGAC) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele ATGGTCAGGCAGGCGCGTCCCGGGCCCATCCGGCCTCCCCAGCCCCTGGCCCTCCCGGTCCCC at 3:52443788 doesn't match CCGGAACAAGACCACATTCCCCTCAGCCTCTCCAGGGACGAGCGCCATCTCCCCCAGCAGACT (flanking bps: CCCGGAACAAGACCACATTCCCCTCAGCCTCTCCAGGGACGAGCGCCATCTCCCCCAGCAGACTG) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele G at 3:178928219 doesn't match C (flanking bps: TCA) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele G at 3:178936091 doesn't match T (flanking bps: ATG) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele G at 5:1295228 doesn't match C (flanking bps: ACG) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele TCAA at 5:56177848 doesn't match TCTG (flanking bps: GTCTGG) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele GAAGA at 5:112174757 doesn't match CAGTA (flanking bps: GCAGTAT) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele GAAGA at 5:112174757 doesn't match CAGTA (flanking bps: GCAGTAT) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele GAAGA at 5:112174757 doesn't match CAGTA (flanking bps: GCAGTAT) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele GAAGA at 5:112174757 doesn't match CAGTA (flanking bps: GCAGTAT) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele AG at 6:41903782 doesn't match CG (flanking bps: CCGT) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
WARNING: Reference allele G at 7:116412043 doesn't match A (flanking bps: CAC) from reference FASTA: /Users/petrids/.vep/homo_sapiens/101_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz
STATUS: Running VEP and writing to: tests/test.vep.vcf
Possible precedence issue with control flow operator at /Users/petrids/opt/anaconda3/envs/genomics/lib/site_perl/5.26.2/Bio/DB/IndexedBase.pm line 805.
```

These warnings are stating that the reference allele in the VCF file don't match the reference sequence. If we can assume both are accurate, then there is a mismatch in the pairing of these two.

I will move on from the example files to those that Ying gave me. These are from Tempus and should be very close if at all different from the VCF files passed into this pipeline. There are two folders at the root directory and I have arbitrarily picked the `TL-19-767B67/` folder. From there, I move into `DNA/` and find the raw VCF files. The file labeled `TL-19-767B67.soma.pindel.vcf` is smaller so I will start with that one.

Before I try to transpose this file, I must covert the new lines from `\r` to `\n`. I also see some issues with quotes around the `##INFO` lines; I have removed those quotes.

Inside the file, the reference genome is GRCh37. Therefore, I set my `--ref-fasta` to GRCh37 and try the conversion. 
```
$ perl vcf2maf.pl --input-vcf $INPUT_VCF --output-maf $OUTPUT_MAF --ref-fasta $REF_FASTA --vep-path $VEP_PATH
ERROR: Provided --filter-vcf is missing or empty: /Users/petrids/.vep/ExAC_nonTCGA.r0.3.1.sites.vep.vcf.gz
$ perl vcf2maf.pl --input-vcf $INPUT_VCF --output-maf $OUTPUT_MAF --ref-fasta $REF_FASTA --ncbi-build=GRCh37 --vep-path $VEP_PATH
ERROR: Provided --filter-vcf is missing or empty: /Users/petrids/.vep/ExAC_nonTCGA.r0.3.1.sites.vep.vcf.gz
```
Without the NCBI build included, it fails for some missing file. If I explicitly include the NCBI build as GRCh37, it fails for the same reason.

I don't quite understand this, but when I include the build as GRCh38, it works. Even though these seem to clash, the script finishes and the MAF file is created.
```
$ perl vcf2maf.pl --input-vcf $INPUT_VCF --output-maf $OUTPUT_MAF --ref-fasta $REF_FASTA --ncbi-build=GRCh38 --vep-path $VEP_PATH
STATUS: Running VEP and writing to: /Users/petrids/ccf/genomics/Tempus_Raw_examples/TL-19-767B67/DNA/TL-19-767B67.soma.pindel.fixed.vep.vcf
Possible precedence issue with control flow operator at /Users/petrids/opt/anaconda3/envs/genomics/lib/site_perl/5.26.2/Bio/DB/IndexedBase.pm line 805.
WARNING: No genotype column for TUMOR in VCF!
WARNING: No genotype column for NORMAL in VCF!
```
Still, there are some warnings. I looked at the input VCF and found that the TUMOR and NORMAL columns were not capitalized. I fixed that and then the script ran without the two explicit WARNINGS. There are also some errors with the genotype string is wrapped with double quotes. When I remove the quotes, the errors do not present. Still some warnings, though. Posted below.

```
$ perl vcf2maf.pl --input-vcf $INPUT_VCF --output-maf $OUTPUT_MAF --ref-fasta $REF_FASTA --ncbi-build=GRCh38 --vep-path $VEP_PATH
STATUS: Running VEP and writing to: /Users/petrids/ccf/genomics/Tempus_Raw_examples/TL-19-767B67/DNA/TL-19-767B67.soma.freebayes.fixed.vep.vcf
Possible precedence issue with control flow operator at /Users/petrids/opt/anaconda3/envs/genomics/lib/site_perl/5.26.2/Bio/DB/IndexedBase.pm line 805.
Argument ""." isn't numeric in array or hash lookup at vcf2maf.pl line 812, <GEN4> line 394.
Argument ""." isn't numeric in array or hash lookup at vcf2maf.pl line 813, <GEN4> line 394.
```

Looking into the `--ncbi-build` parameter. I don't like that I have to set it to `GRCh38` even when I am not using that build.

According to the source, it is used for a few things.
 - It is used as a check in the filtering step;
 - it is used in the `vep` command as the `--assembly` parameter;
 - finally, it is used in the `NCBI_Build` column in the output MAF file.

Still, using VEP is optional. The tool can use what is in the VCF file alone to construct a MAF file.

```
perl vcf2maf.pl --input-vcf $INPUT_VCF --output-maf $OUTPUT_MAF --ref-fasta $REF_FASTA --ncbi-build=humanG1Kv37 --inhibit-vep
```

However, the output MAF is very much bare and more plainly inaccurate.

```
Hugo_Symbol	Entrez_Gene_Id	Center	NCBI_Build	Chromosome	Start_Position	End_Position	Strand	Variant_Classification	Variant_Type	Reference_Allele	Tumor_Seq_Allele1	Tumor_Seq_Allele2	dbSNP_RS	dbSNP_Val_Status	Tumor_Sample_Barcode	Matched_Norm_Sample_Barcode	Match_Norm_Seq_Allele1	Match_Norm_Seq_Allele2	Tumor_Validation_Allele1	Tumor_Validation_Allele2	Match_Norm_Validation_Allele1	Match_Norm_Validation_Allele2	Verification_Status	Validation_Status	Mutation_Status	Sequencing_Phase	Sequence_Source	Validation_Method	Score	BAM_File	Sequencer	Tumor_Sample_UUID	Matched_Norm_Sample_UUID	HGVSc	HGVSp	HGVSp_Short	Transcript_ID	Exon_Number	t_depth	t_ref_count	t_alt_count	n_depth	n_ref_count	n_alt_count	all_effects	Allele	Gene	Feature	Feature_type	Consequence	cDNA_position	CDS_position	Protein_position	Amino_acids	Codons	Existing_variation	ALLELE_NUM	DISTANCE	STRAND_VEP	SYMBOL	SYMBOL_SOURCE	HGNC_ID	BIOTYPE	CANONICAL	CCDS	ENSP	SWISSPROT	TREMBL	UNIPARC	RefSeq	SIFT	PolyPhen	EXON	INTRON	DOMAINS	AF	AFR_AF	AMR_AF	ASN_AF	EAS_AF	EUR_AF	SAS_AF	AA_AF	EA_AF	CLIN_SIG	SOMATIC	PUBMED	MOTIF_NAME	MOTIF_POS	HIGH_INF_POS	MOTIF_SCORE_CHANGE	IMPACT	PICK	VARIANT_CLASS	TSL	HGVS_OFFSET	PHENO	MINIMISED	ExAC_AF	ExAC_AF_AFR	ExAC_AF_AMR	ExAC_AF_EAS	ExAC_AF_FIN	ExAC_AF_NFE	ExAC_AF_OTH	ExAC_AF_SAS	GENE_PHENO	FILTER	flanking_bps	vcf_id	vcf_qual	ExAC_AF_Adj	ExAC_AC_AN_Adj	ExAC_AC_AN	ExAC_AC_AN_AFR	ExAC_AC_AN_AMR	ExAC_AC_AN_EAS	ExAC_AC_AN_FIN	ExAC_AC_AN_NFE	ExAC_AC_AN_OTH	ExAC_AC_AN_SAS	ExAC_FILTER	gnomAD_AF	gnomAD_AFR_AF	gnomAD_AMR_AF	gnomAD_ASJ_AF	gnomAD_EAS_AF	gnomAD_FIN_AF	gnomAD_NFE_AF	gnomAD_OTH_AF	gnomAD_SAS_AF	vcf_pos
Unknown	0	.	humanG1Kv37	1	8073424	8073424	+	IGR	SNP	C	C	G	novel		TUMOR	NORMAL	C	C																					176	52	124	533	533	0																																																																.	CCT	1:8073424_C/G	3786.08																					8073424
```

The gene symbol and gene id are missing, the classification is not right, and many other fields are empty.

At this stage, we must assess what information we would like in the result MAF and how we would like to get it. There is a lot of information in the INFO section of the VCF however it must be pulled out manually (at with custom scripts). We don't know, at this time, what was used to generate that information and whether we trust that source. Additionally, do we know that it will stay static over the months / years we run this pipeline. Rather, should we do this portion ourselves? We can use VEP for determining the effect of the variant. This is a standard method and one that we can supervise if changes are necessary.

There is a spectrum of options here. We can rely heavily on the INFO fields in the VCF given to us, use VEP to standardize, or something in-between. It is up to us.
