# DNA Sequence Analysis Using Biopython

## Project Overview

This project explores basic DNA sequence analysis using Python and the Biopython library.

It uses four sample DNA sequences to demonstrate how Biopython can be used to manipulate biological sequences, calculate sequence properties, and perform basic molecular biology operations.

This is a beginner bioinformatics project developed as part of my journey into computational biology and bioinformatics.

## Features

The notebook performs the following analyses:

- **Sequence length:** Determines the length of each DNA sequence in base pairs.
- **Nucleotide counting:** Counts the occurrences of adenine (A), thymine (T), guanine (G), and cytosine (C).
- **GC content:** Calculates the GC fraction of each sequence.
- **Complementary sequence:** Generates the complementary DNA strand.
- **Reverse complement:** Generates the reverse complement of each sequence.
- **Transcription:** Converts DNA sequences into their corresponding RNA sequences, assuming the input is the coding strand in the correct orientation.
- **Translation:** Translates the RNA sequences into amino acid sequences using the standard genetic code.
- **Sequence comparison:** Identifies the sequence with the highest GC content and the longest sequence.
- **Incomplete codon checking:** Identifies sequences whose lengths are not divisible by three and prints a warning.

## Technologies Used

- Python
- Biopython
- Jupyter Notebook

## Installation

Install Biopython using pip:

```bash
pip install biopython
```

Install Jupyter Notebook if it is not already available:

```bash
pip install notebook
```

## Usage

1. Clone or download this repository.
2. Open the Jupyter Notebook.
3. Execute the notebook cells in order.
4. Examine the sequence properties and analysis results.

## Project Structure

```text
biopython-sequence-analysis/
│
├── README.md
└── DNA_sequence_analysis.ipynb
```

## Biological Assumptions and Limitations

- The DNA sequences used in this project are artificial sample sequences.
- The input sequences are treated as coding DNA strands in the correct 5′ to 3′ orientation for transcription.
- Translation uses the standard genetic code (translation table 1).
- A sequence length divisible by three does not necessarily indicate a complete coding sequence.
- Sequences with incomplete trailing codons are flagged, but the notebook still attempts translation. Biopython may ignore the incomplete trailing nucleotides.

## Learning Objectives

This project was developed to practise:

- Python dictionaries and loops.
- Biological sequence manipulation.
- Basic molecular biology concepts.
- Using Biopython's `Seq` object and `gc_fraction()` function.
- Applying programming concepts to bioinformatics problems.

## Author
Me: Chibuikem Ofobuike
Created as part of my ongoing learning in Python, bioinformatics, and computational biology. I hope you it's great!
