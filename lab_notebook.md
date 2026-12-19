# Lab Notebook
## Differential Expression of Electric Organ Tissue Across the _Campylomormyrus_ Genus
 
**Start date: August 27, 2026**

**Repository:** /projects/bgmp/hbalmer/bioinfo/Bi623/Project-2-Electric-organ-RNA-seq-analysis/
 
**Project Overview:**
Perform an initial differential expression analysis between electric organ and skeletal muscle RNA-seq reads sourced from multiple species and hybrids within the _Campylomormyrus_ genus from an open-source paired-seq Illumina dataset. 

## Background
The mormyrid fish clade, _Campylomormyrus_, contains over 200 species of fish each with their own unique ability to emit electrical signals from an electric organ (EO) located within their caudal peduncle, the “stem” of their tail. The mormyrid genus Campylomormyrus is endemic to the Congo River in Africa whose speciation is thought to be primarily due to differences in their electrical characteristics. Despite their narrow distribution across a shared environment, species within Campylomormyrus present a unique opportunity to study both the genetic and phenotypic underpinnings of speciation through their diverse array of electrical signals, a quantifiable trait through signal duration and waveform. 

## Data Generation and References
Open source electric organ data was originally produced over two published studies:
1. Cheng F et al., "Gene and Allele-Specific Expression Underlying the Electric Signal Divergence in African Weakly Electric Fish.", Mol Biol Evol, 2024 Feb 1;41(2)

      _Accession# PRJNA1005244_

2. Cheng F et al., "Gene and allele-specific expression during electric organ ontogeny in African weakly electric fish (Campylomormyrus).", Commun Biol, 2026 Jan 10;9(1):227

      _Accession# PRJNA1005245_

The methods for the PRJNA1005244 dataset are [published](https://doi.org/10.1093/molbev/msae021) and the methods for the PRJNA1005245 dataset are written in the third chapter of a [thesis](https://publishup.uni-potsdam.de/opus4-ubp/frontdoor/deliver/index/docId/63017/file/cheng_diss.pdf).

This [kit](https://www.revvity.com/product/nex-rapid-dir-rna-seq-kit-2-0-8rxn-nova-5198-01) was used during library preparation. 

This [paper](https://academic.oup.com/bfg/article/19/5-6/339/5837822) was used as a general guide for the RNA seq analysis pipeline.


## Environment & Reproducibility
 
| Item | Details |
|---|---|
| OS | Windows 11 |
| Compute resource | Talapas HPCC |
| Package manager | Pixi |
| Environment file location | Electric-organ-RNA-seq-analysis/pixi.toml |
| fastqc Version | 0.12.1 |
| cutadapt Version | 5.2 |
| trimmomatic Version | 0.41 |
| sra-tools Version | 3.4.1 |
| samtools Version | 1.24 |
| numpy version | 2.5.2 |
| star version | 2.7.10b |
| matplotlib version | 3.11.1 |
| htseq version | 2.1.2 |
| agat version | 1.7.0 |
 
**Environment setup notes:**
```bash
# inside Project-2-Electric-organ-RNA-seq-analysis directory
pixi init
pixi add fastqc cutadapt trimmomatic sra-tools samtools numypy star matplotlib htseq agat
pixi shell
```
 
---

### 2026-08-27
 
**Goal for today:**
Download two RNA-seq SRR files (SRR25630296 and SRR25630382) with sra toolkit and perform fastqc analysis

_Note: There are many other SRR files associated with this dataset, however each student was provided two to work with initially. Each student's outputs from their two SRR files were compiled into one large file for later steps to work with entire dataset._ 

 
**Results / Output:**

All sra toolkit fastq file outputs and fastqc zipped output data stored in srr_data/ except for 4 output html files which are stored in 1.Data_Import_and_QC/

bash script for importing SRR files and fastqc analysis: [1.Data_Import_and_QC/srr_fetch_and_qc.sh](./1.Data_Import_and_QC/srr_fetch_and_qc.sh)

**Summary**:
Overall, both the forward and reverse reads between my two SRR datasets are very similar based on the analyses performed by FastQC.
All the files are consistent in what FastQC flagged too- with per base sequence content having irregularities withint the first 10 bases suggesting that all the RNA sequences share a sequence motif in the beginning likely due to a primer bonding region or barcode. 
All the files also were flagged for sequence duplication levels which is consistent with RNA since certain transcripts will be repeated due to being upregulated.
Of note, all the files except SRR25630296_2.fastq were flagged for per tile sequence quality which could be worth looking into.
 

**Next steps:**
 RNA seq data adapter trimming with cutadapt and trimmomatic


---
### 2026-09-02

**Steps performed**
1. Cutadapt adapter removal/trimming
2. Trimmomatic quality trimming of adapter-removed reads
3. Plotting read length distributions in R
 
 
**Results / Output:**

[bash script with cutadapt and trimmomatic code](./1.Data_Import_and_QC/read_trimming.sh)

```bash
# sanity check of the adapter sequences in the files prior to trimming
# confirmed that both adapters are 3' adapters because they are at end of sequence with below bash command
sed -n "2~4p" SRR25630296_1.fastq | grep -E "AGATCGGAAGAGCACACGTCTGAACTCCAGTCA"
sed -n "2~4p" SRR25630296_2.fastq | grep -E "AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT"
``` 

---
#### Cutadapt 

Output:
```
# SRR25630296
99.1% of my total (R1 and R2) reads were able to have their adapters trimmed within the SRR25630296 dataset. 

Total basepairs processed: 13,160,188,500 bp
  Read 1: 6,580,094,250 bp
  Read 2: 6,580,094,250 bp
Total written (filtered):  13,045,142,790 bp (99.1%)
  Read 1: 6,522,268,610 bp
  Read 2: 6,522,874,180 bp

# SRR25630382
96.3% of my total (R1 and R2) reads were able to have their adapters trimmed within the SRR25630382 dataset.

Total basepairs processed: 2,092,781,400 bp
  Read 1: 1,046,390,700 bp
  Read 2: 1,046,390,700 bp
Total written (filtered):  2,015,776,099 bp (96.3%)
  Read 1: 1,006,872,613 bp
  Read 2: 1,008,903,486 bp
```

#### Trimmomatic

Parameters:
- LEADING: quality of 3
- TRAILING: quality of 3
- SLIDING WINDOW: window size of 5 and required quality of 15
- MINLENGTH: 35 bases

File output:
- SRR25630296_1_trimmed.paired.fq.gz
- SRR25630296_1_trimmed.unpaired.fq.gz
- SRR25630296_2_trimmed.paired.fq.gz
- SRR25630296_2_trimmed.unpaired.fq.gz
- SRR25630382_1_trimmed.paired.fq.gz
- SRR25630382_1_trimmed.unpaired.fq.gz
- SRR25630382_2_trimmed.paired.fq.gz
- SRR25630382_2_trimmed.unpaired.fq.gz

Bash pipeline to obtain read length distribution counts:
```bash
zcat {SRR*_trimmed.paired.fq.gz} | sed -n "2~4p" | awk '{print length($0)}' | sort -n | uniq -c > srr_data/SRR*_trimmed.counts
```

[Plotting of read length distribution script](./1.Data_Import_and_QC/SRR_len_dist_plots.R)

![Read distribution of SRR25630296](./1.Data_Import_and_QC/SRR25630296_trimmed_seq_len_dist.png)

![Read distribution of SRR25630382](./1.Data_Import_and_QC/SRR25630382_trimmed_seq_len_dist.png)

#### Summary stats:

|Dataset|Tool|Time|%CPU|Memory|
|---|---|---|---|---|
|SRR25630296|cutadapt|1:21|449|97628|
|SRR25630296|trimmomatic|4:25|1002|11946616|
|SRR25630382|cutadapt|0:0.08|87|63252|
|SRR25630382|trimmomatic|0:40|1032|10418032|


**Next steps:**
 Perform seq alignment with STAR and produce SAM file for mapped and unmapped reads.

### 2026-09-03
 
**Steps performed**
1. Download Campylomormyrus compressirostris genome (fasta and gff) files
2. Convert gff to gtf with agat for STAR input 
3. Create STAR db with fasta and gtf files
4. Perform STAR alignment with trimmed paired forward and reverse reads generated on 9/2 (see above)
5. Compute mapped/unmapped in each output SAM file
6. Compute counts with htseq-count

 
**Results / Output:**

#### Steps 1-4:
Downloaded the publicly available *Campylomormyrus compressirostris* genome fasta and gff file from [Dryad](https://datadryad.org/dataset/doi:10.5061/dryad.c59zw3rcj)

bash script with gff file conversion and star database creation and alignment: [2.Alignment_and_Counts/star_run.sh](./2.Alignment_and_Counts/star_run.sh)

- gtf file: 2.Alignment_and_Counts/campylomormyrus.gtf
- STAR database: 2.Alignment_and_Counts/camp_db/
- SAM file outputs: 
    - 2.Alignment_and_Counts/SRR25630296_alignment/SRR25630296.aligned.samAligned.out.sam
    - 2.Alignment_and_Counts/SRR25630382_alignment/SRR25630382.aligned.samAligned.out.sam

Python script for SAM file mapping counts: [2.Alignment_and_Counts/SAM.parse.py](./2.Alignment_and_Counts/SAM.parse.py)

```bash
# Counting of mapped and unmapped reads from alignment sam files
./SAM.parse.py -f ./SRR25630296_alignment/SRR25630296.aligned.samAligned.out.sam
Unmapped reads: 4583682
Mapped reads: 82388670

./SAM.parse.py -f ./SRR25630382_alignment/SRR25630382.aligned.samAligned.out.sam
Unmapped reads: 664650
Mapped reads: 13152004
``` 

#### Steps 5-6:

htseq run script for SRR25630296 forward strand: [htseq_296_for.sh](./2.Alignment_and_Counts/htseq_296_for.sh)

htseq run script for SRR25630296 reverse strand: [htseq_296_rev.sh](./2.Alignment_and_Counts/htseq_296_rev.sh)

htseq run script for SRR25630382 forward strand: [htseq_382_for.sh](./2.Alignment_and_Counts/htseq_382_for.sh)

htseq run script for SRR25630382 reverse strand: [htseq_382_rev.sh](./2.Alignment_and_Counts/htseq_382_rev.sh)

htseq output files:
- SRR25630296 forward strand: SRR25630296.str.stv
- SRR25630296 reverse strand: SRR25630296.rev.tsv
- SRR25630382 forward strand: SRR25630382.str.stv
- SRR25630382 reverse strand: SRR25630382.rev.stv

```bash
# Calculating %mapped from htseq counts within forward and reverse strands

#SRR25630296: reverse
grep -v "__" SRR25630296.rev.tsv | awk '{sum += $2} END {print sum}'
24281412

awk '{sum += $2} END {print sum}' SRR25630296.rev.tsv
43486176

24281412/43486176 * 100 = 55.84%

#SRR25630296: stranded
grep -v "__" SRR25630296.str.stv | awk '{sum += $2} END {print sum}'
1253838
awk '{sum += $2} END {print sum}' SRR25630296.str.stv
43486176

24281412/43486176 * 100 = 2.88%

#SRR25630382: reverse
grep -v "__" SRR25630382.rev.tsv | awk '{sum += $2} END {print sum}'
3524485
awk '{sum += $2} END {print sum}' SRR25630382.rev.tsv
6908327

3524485/6908327 * 100 = 51.02%

#SRR25630382: stranded
grep -v "__" SRR25630382.str.tsv | awk '{sum += $2} END {print sum}'
186582
awk '{sum += $2} END {print sum}' SRR25630382.str.tsv
6908327

186582/6908327 * 100 = 2.70%
```
#### Summary Stats:

|Step|Tool|Time|%CPU|Memory|
|---|---|---|---|---|
|GFF to GTF conversion|agat|19:29|97|27503676|
|Database creation|STAR|4:45|453|22706468|
|SRR25630296 alignment|STAR|6:57|1472|12789900|
|SRR25630382 alignment|STAR|1:18|1324|12419780|
|SRR25630296 stranded count |htseq|24:16|99|154660|
|SRR25630296 reverse count |htseq|44:41|99|155060|
|SRR25630382 stranded count |htseq|7:41|100|153896|
|SRR25630382 reverse count |htseq|7:59|99|153376|

---
**Next steps:**
Visualize differential gene expression

### 2026-09-10

**Environment:**
| Item | Details |
|---|---|
| OS | Windows 11 |
| Compute resource | RStudio 4.6.1 |
| Environment file location | /mnt/c/Users/HannahBalme/Desktop/Bi623_ICA/Project-2-Electric-organ-RNA-seq-analysis |

**Steps performed**
1. Download and read in collective htseq class data files from Talapas
2. Filter out low count reads with cpm approach
    - Threshold: cpm > 0.5 
    - Transcripts passing cpm threshold must also be present in at least 2 species
3. Normalize data twice over (once for general normalization and once for dimensionality reduction)
4. Plot PCAs and heatmaps 
5. Identify differentially expressed genes between every species comparison
6. Plot with volcano plot 
    - Note: inversed plotting by accident, EO is baseline and SM differences is what is being plotted
 
**Commands / scripts run:**

Collective htseq output files: [2.Alignment_and_Counts/counts_tar/](./2.Alignment_and_Counts/counts_tar/)

Metadata file: [RNAseq_metadata_campy.csv](./metadata/RNAseq_metadata_campy.csv)

R Script: [3.Visualization/DE_analysis_plots.Rmd](./3.Visualization/DE_analysis_plots.Rmd)
 
**Results / Output:**

*_Note: One of the skeletal muscle samples (SRR25630366 from Cco) was deviant and consistently clustered with the electric organ samples so I removed this sample and reran all analyses and plots without it._*

Key:

EO: electrical organ

SM: skeletal muscle


**Heatmaps and Dendrograms:** 

Euclidean Heatmap:
![Euclidean heatmap](./3.Visualization/Euclidean_heatmap_rlog_transformed.png)

Poisson heatmap:
![Poisson heatmap](./3.Visualization/Poisson_heatmap_not_transformed.png)

The plots both show that the EO and SM tissues are clustering together with the exception of one sample (Cco-SM) that is clustering with the EO samples in both plots (not pictured). Of note, the Poisson plot displays more noise than the Euclidean plot.

**Dimensionality Reduction and Clustering:**

PCA:
![PCA](./3.Visualization/PCA.png)

Generalized PCA:
![Generalized PCA](./3.Visualization/Generalized_PCA.png)

Multidimensional Scaling:
![MDS plot](./3.Visualization/MDS.png)

All of the above approaches cluster very clearly between tissue types with the exception of the deviant skeletal muscle sample. However, they don't all differ between species equally. The MDS plot (which is the plot the researchers ended up putting in their paper) provides the clearest clustering between species followed by the PCA which mildly follows a similar clustering pattern and then the generalized PCA doesn't visualize any clustering between species. The regular PCA assumes your data follows a normal distribution while the generalized PCA does not assume this whereas the MDS approach specifically is designed for examining a distance matrix to compute pair-wise distances. The distance matrix we calculated for the heatmaps above is perfect for an MDS plot.

**Fold Change and Visualization:**

Volcano plot:
![Volcano plot](./3.Visualization/Volcano.png)

| Transcript with highest average fold change across all species| fold change |
|---|---|
|snap_masked-ptg001143l-processed-gene-2.56-mRNA-1|7.473518|

![Counts of transcript](./3.Visualization/snap_masked_transcript_counts.png)
---
<br>

| Transcripts with lowest average adjusted p-values | p-value |
|---|---|
|maker-ptg000555l-snap-gene-1.19-mRNA-1	|3.808088e-104|
|maker-ptg001270l-snap-gene-47.16-mRNA-1|1.493256e-96|
|maker-ptg000070l-snap-gene-5.18-mRNA-1	|1.846408e-80|
|snap_masked-ptg000102l-processed-gene-12.45-mRNA-1|3.239214e-76|
|maker-ptg000361l-snap-gene-40.32-mRNA-1|1.031235e-70|
---
