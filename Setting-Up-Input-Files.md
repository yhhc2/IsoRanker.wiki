## Using IsoSeq Data (Option 1)

If you are using IsoSeq data, the input files needed for this package can be obtained using this workflow: [https://github.com/StergachisLab/IsoSeq_smk](https://github.com/StergachisLab/IsoSeq_smk)

This schematic summarizes some of they key features of the workflow using 2 patients as an example:
![Joint_isoseq_processing](https://github.com/user-attachments/assets/bafa2ced-b0f3-4111-9488-e46f45d50141)

This workflow creates a combined read_stat.txt file that contains transcript reads from all samples and the isoform assigned to each read. It also creates a pigeon_classification.txt file that provides annotations for each isoform. 

## Using Pre-made Expression Matrix (Option 2)

If you are using a pre-made expression matrix where the rows are isoforms and columns are samples, then please follow the instructions in the [Jupyter notebooks] (https://github.com/yhhc2/IsoRanker/wiki#usage) when assigning the input file paths. This is indicated as "Option 2" in the notebooks. The input expression matrix should be counts-based. Conversion to TPM is done by the package.

The sample (column names) of the expression matrix should match the "sample" column of the sample_info file used.