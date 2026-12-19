# Bi623 Project 2: Electric organ RNA-seq differential analysis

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
pixi init
pixi add fastqc cutadapt trimmomatic sra-tools samtools numypy star matplotlib htseq agat
pixi shell
```

## Data Generation:
All RNA-seq data was sourced from two separate Cheng et al. studies (PRJNA1005244, PRJNA1005245). Raw data quality was inspected with the fastqc package and adapters and reads were quality trimmed with cutadapt and trimmomatic, respectively. All reads were then aligned to the _Campylomormyrus compressirostris_ genome with STAR and transcript counts were generated with htseq.

Below are the mapped and unmapped read counts from STAR output with two of the SRR data files.

```bash
# SRR25630296
Unmapped reads: 4583682
Mapped reads: 82388670

#SRR25630382
Unmapped reads: 664650
Mapped reads: 13152004
``` 


## Data Exploration:

Data visualization revealed one skeletal muscle sample (Cco-SM from SRR25630366) that consistently clustered with the electric organ samples and was removed from the dataset (not pictured in plots below). Otherwise, all skeletal muscle and electric organ samples clustered together very consistently in both a Euclidean-distance heatmap and a multidimensional scaling plot.

In the MDS plot, the electric organ samples appear to mildly cluster by species, while in the skeletal muscle samples this pattern is not present. Because the speciation of the Campylomormyrus genus is thought to be due to convergent divergences in electrocommunication that impacted breeding and feeding patterns, this clustering makes biological sense. 

**Euclidean Heatmap:**
![Euclidean heatmap](./3.Visualization/Euclidean_heatmap_rlog_transformed.png)

**Multidimensional Scaling Plot:**
![MDS plot](./3.Visualization/MDS.png)

## Differential Analysis

**Volcano plot:**
![Volcano plot](./3.Visualization/Volcano.png)

| Transcript with highest average fold change across all species| fold change |
|---|---|
|snap_masked-ptg001143l-processed-gene-2.56-mRNA-1|7.473518|

**Transcript Counts by Sample:**
![Counts of transcript](./3.Visualization/snap_masked_transcript_counts.png)


## References
Cheng F et al., "Gene and Allele-Specific Expression Underlying the Electric Signal Divergence in African Weakly Electric Fish.", Mol Biol Evol, 2024 Feb 1;41(2)

Cheng F et al., "Gene and allele-specific expression during electric organ ontogeny in African weakly electric fish (Campylomormyrus).", Commun Biol, 2026 Jan 10;9(1):227






