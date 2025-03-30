## Introduction

This package takes in bulk transcript sequencing data and calculates test statistics that can be used to rank isoforms and genes undergoing functional changes in a sample compared to other samples.

Prior to using this package, an expression matrix of transcript counts should be obtained where the rows are samples and the columns are isoforms. To see examples of these expression matrices, please visit `Output_Unzipped/Output/intermediate/expression_matrix.tsv` in each of the [examples](https://github.com/yhhc2/IsoRanker/tree/main/examples). 

Using the expression matrix along with annotation files for the samples and the isoforms, test statistics can be calculated for different functional effects, and these test statistic values can be used to rank each isoform and gene within a sample based on the magnitude and uniqueness of the effect:
* **Nonsense mediated decay (NMD)**: isoforms/genes expressed higher with CHX (cycloheximide, an NMD inhibitor) compared to non-CHX.
* **Expression outlier**: differentially expressed (gain or loss of expression) isoforms/genes compared to control individuals.
* **Allelic Imbalance**: genes with haplotype-specific gain or loss of expression.

![Ranking](https://github.com/user-attachments/assets/bc17da37-f548-4a6d-b033-b79cdc8b55f9)

For specifics on how the test statistics are calculated and used for ranking isoforms, please [see these slides](https://docs.google.com/presentation/d/1QMtpavZtk7WnvgzzZJHgNS349EH08Kvn/edit#slide=id.p1)

Two values will be calculated for each isoform-patient combination or gene-patient combination:
1. Test statistic: This measures the amount of functional change the isoform or gene is undergoing within the patient. A larger test statistic value indicates a stronger functional effect. 
2. Median based Z-score of the test-statistic: This measures the uniqueness of functional change the isoform or gene is undergoing within the patient compared to the other patients in the expression matrix. A larger median based Z-score indicates a more unique functional effect.

The test statistic and median based Z-score can then be used to rank the isoforms and genes within each patient based on whether they are undergoing large magnitude and unique functional effects within the patient.

## Installation

`pip install git+https://github.com/yhhc2/IsoRanker.git`

## Usage

Using toy examples with random data, I show how to structure the input for different use-cases for this package, how to use the package in a python script, and what the structure of the output files should look like:

1. If you have long-read transcript data and you are hoping to find gene/isoform expression outliers, please see: [https://github.com/yhhc2/IsoRanker/tree/main/examples/Expression](https://github.com/yhhc2/IsoRanker/tree/main/examples/Expression)

2. If you have long-read transcript data with haplotype phasing information and you are hoping to find gene/isoform expression outliers and allelic imbalance outliers, please see: [https://github.com/yhhc2/IsoRanker/tree/main/examples/Expression_AllelicImbalance](https://github.com/yhhc2/IsoRanker/tree/main/examples/Expression_AllelicImbalance)

3. If you have CHX-treated and non-treated paired long-read transcript data and you are hoping to find gene/isoform expression outliers and NMD outliers, please see: [https://github.com/yhhc2/IsoRanker/tree/main/examples/Expression_NMD](https://github.com/yhhc2/IsoRanker/tree/main/examples/Expression_NMD)

4. If you have CHX-treated and non-treated paired long-read transcript data with haplotype phasing and you are hoping to find gene/isoform expression outliers, NMD outliers, and allelic imbalance outliers, please see: [https://github.com/yhhc2/IsoRanker/tree/main/examples/Expression_AllelicImbalance_NMD](https://github.com/yhhc2/IsoRanker/tree/main/examples/Expression_AllelicImbalance_NMD)
