**Date**: Dec 11, 2026

**Slides**: [Google Slides](https://docs.google.com/presentation/d/1QYcXK0AadzQHW9Omk0u1-ho0_Yi0zt2BPnT_D6o2kOA/edit?usp=sharing)

**AI in biology**: proteins and DNA as languages, protein and DNA language models and how they differ from text LLMs, protein structure prediction (CASP, AlphaFold2, ESMFold, AlphaFold3 and open models). The lesson starts with the homework check and ends with a video we watch together.

## Notebook

* [01_bio_lm.ipynb](01_bio_lm.ipynb): bonus exercise, runs in a few minutes on a T4. Part A: the ESM-2 protein language model (tokens, filling in hidden amino acids, embeddings of real proteins from UniProt). Part B: DNA classification on the [Genomic Benchmarks](https://github.com/ML-Bioinfo-CEITEC/genomic_benchmarks): a k-mer baseline versus frozen embeddings versus fine-tuning the GROVER DNA language model (T4 GPU runtime)

## Links

* [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk)
* [UniProt](https://www.uniprot.org), the database of protein sequences
* Grešová et al.: [Genomic benchmarks: a collection of datasets for genomic sequence classification](https://doi.org/10.1186/s12863-023-01123-8), BMC Genomic Data, 2023
