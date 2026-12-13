
# SWIF-TE

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Version](https://img.shields.io/badge/Version-3.5-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Linux-blue.svg)

SWIF-TE (Short-read Whole-genome Insertion Finder for Transposable Elements) is a command-line bioinformatics tool designed to identify non-reference transposable element insertions (TIPs) using short-read sequencing data.

SWIF-TE was developed to reduce the computational resources required for TIP detection, particularly in large and complex genomes and population-scale datasets.

<img src="SWIF-TE_final.png" alt="Overview of the SWIF-TE workflow">

## Features

- **Memory efficiency:** SWIF-TE processes SAM files in small chunks to reduce memory requirements.
- **Computational efficiency:** SWIF-TE is designed for rapid detection of candidate TE insertions, facilitating analysis across large numbers of individuals.
- **Adjustable parameters:** Users can modify alignment length thresholds to accommodate different sequencing read lengths and datasets.
- **Reference-based detection:** SWIF-TE uses alignments against a reference genome and a TE sequence library to identify candidate non-reference TE insertions.

Detection accuracy depends on sequencing depth, read length, alignment quality, TE library composition, and parameter selection. Predicted insertions should be considered candidates for downstream analysis and validation.

## Software Version

Current version: **SWIF-TE v3.5**

## Source Code

SWIF-TE was developed using the Xojo programming language and development environment.

The original source code is available in Xojo's human-readable XML project format:

- [SWIFTE3.5.xojo_xml_project](SWIFTE3.5.xojo_xml_project)

The project file can be inspected using a text editor or opened in a compatible Xojo development environment for modification and compilation.

The precompiled Linux executable is also provided for users who wish to run SWIF-TE without compiling the source code.

Xojo is not required to run the precompiled executable.

## Software Requirements

- Linux operating system
- Bowtie2 for sequence alignment
- A reference genome in FASTA format
- A TE sequence library in FASTA format
- Short-read sequencing data in FASTQ format
- Standard Unix command-line utilities
- Trimmomatic or an equivalent read-trimming tool (recommended)

### Shared Library Dependencies

SWIF-TE may require shared libraries, including `libunwind`, depending on the operating system and system configuration.

On Ubuntu or Debian-based systems, the runtime dependency can typically be installed using:

```bash
sudo apt-get install libunwind8
```

To identify missing shared library dependencies, run:

```bash
ldd SWIFTEv35
```

Missing dependencies may need to be installed at the system level or provided in the SWIF-TE library directory.

## Getting Started

### 1. Download SWIF-TE

Clone the GitHub repository:

```bash
git clone https://github.com/HirschLabUMN/SWIFTE.git
cd SWIFTE/
```

Alternatively, download the repository as a ZIP archive from GitHub.

### 2. Installation

Extract the precompiled executable:

```bash
unzip SWIFTEv35.zip
```

Navigate to the directory containing the executable, if necessary, and make the executable accessible:

```bash
chmod +x SWIFTEv35
```

### 3. Test the Installation

Run SWIF-TE without arguments:

```bash
./SWIFTEv35
```

If a shared library error occurs, run:

```bash
ldd SWIFTEv35
```

If the issue persists, submit a GitHub issue and include the output of this command, along with your operating system and SWIF-TE version.

## Usage

### Data Preparation

SWIF-TE requires two SAM files generated from the same set of sequencing reads:

1. Reads aligned to the reference genome.
2. Reads aligned to a TE sequence library.

Bowtie2 was used for alignment during SWIF-TE development and benchmarking. Other aligners may be compatible but have not been formally evaluated.

### 1. Index the Reference Genome and TE Library

Build the reference genome index:

```bash
bowtie2-build Thal_genome.fa Thal
```

Build the TE library index:

```bash
bowtie2-build athaTEref_RU.lib Rep
```

A species-specific TE library can be generated using RepeatModeler or obtained from an existing curated TE database.

### 2. Prepare Sequencing Reads

SWIF-TE was developed primarily for 150-bp single-end Illumina sequencing reads.

Reads as short as 100 bp may also be used, although reduced sensitivity may occur. Longer Illumina reads have not been formally evaluated.

Paired-end reads can be processed as single-end reads by concatenating the two FASTQ files:

```bash
cat reads_R1.fastq reads_R2.fastq > reads_combined.fastq
```

When combining paired-end reads, ensure that every read has a unique identifier. See the Notes section for an example of how to rename reads.

### 3. Trim Sequencing Reads

Adapter and quality trimming is recommended before alignment.

Trimmomatic was used during SWIF-TE development, although other trimming tools may also be used.

Example for single-end reads:

```bash
trimmomatic SE -threads 16 -phred33 \
    reads.fastq reads_trimmed.fastq \
    ILLUMINACLIP:all_illumina_adapters.fa:2:20:10 \
    LEADING:3 TRAILING:3 MINLEN:25
```

Replace `all_illumina_adapters.fa` with the appropriate adapter sequence file for your sequencing data.

### 4. Align Reads to the Reference Genome

Align the sequencing reads to the indexed reference genome using Bowtie2 in local alignment mode:

```bash
bowtie2 -p 4 \
    -x Thal \
    -U reads_trimmed.fastq \
    -S genomic.sam \
    --local
```

For more divergent sequences, the `--very-sensitive-local` alignment preset may be considered.

### 5. Align Reads to the TE Library

Align the same sequencing reads to the indexed TE library:

```bash
bowtie2 -p 4 \
    -x Rep \
    -U reads_trimmed.fastq \
    -S rpt.sam \
    --local
```

Ensure that the same read identifiers are retained in both SAM files.

## Running SWIF-TE

Run SWIF-TE using the genome-aligned and TE-aligned SAM files:

```bash
./SWIFTEv35 genomic.sam rpt.sam
```

### Adjustable Parameters

SWIF-TE accepts two user-defined alignment length thresholds.

The default values are 40 bp and 40 bp.

To explicitly specify these values, run:

```bash
./SWIFTEv35 genomic.sam rpt.sam 40,40
```

These thresholds can be adjusted according to sequencing read length and dataset characteristics.

Parameter selection may affect both precision and sensitivity. Users are encouraged to evaluate parameter settings appropriate for their datasets.

## Output

Upon successful completion, SWIF-TE reports the name of the output file containing candidate TE insertion predictions.

The output is a tab-delimited file containing the following columns:

| Column | Description |
| --- | --- |
| chr/Scaffold | Reference genome chromosome or scaffold containing the predicted insertion. |
| Raw_pos | Raw alignment position of the supporting read. This should not be used as the final insertion coordinate. |
| TE_ID | Identifier of the candidate TE, obtained from the supplied TE library. |
| Align_info | Alignment information, including CIGAR strings and strand information. |
| Final_position | Predicted 1-based insertion position in the reference genome. |
| TE_ID_score | Score used to prioritize candidate TE identities when supporting reads disagree on TE identity at the same genomic position. |

### Sorting and Filtering Output

The raw output can be sorted by chromosome and predicted insertion position:

```bash
sort -k1,1V -k5,5n genomic.sam.inserts.txt
```

The repository also provides the `clean_SWIFTE.sh` script for post-processing SWIF-TE predictions.

This script updates the output header and filters predictions according to read support, with a default minimum of five supporting reads.

The minimum read-support threshold should be considered in the context of sequencing depth and the desired balance between precision and sensitivity.

## Example Dataset

An example dataset is provided to demonstrate SWIF-TE usage and verify that the software runs successfully.

### 1. Prepare the Example Data

```bash
cd example_data/
gunzip rpt.sam.gz
gunzip genomic.sam.gz
cd ..
```

### 2. Run SWIF-TE

```bash
./SWIFTEv35 example_data/genomic.sam example_data/rpt.sam
```

### 3. Sort the Output

```bash
sort -k1,1V -k5,5n genomic.sam.inserts.txt
```

Use the output filename and location reported by SWIF-TE if they differ from the example above.

### 4. Expected Insertion Positions

The example dataset contains TE insertions at the following reference positions:

| Position | TE |
| --- | --- |
| 1000000 | TNAT1A |
| 2000000 | AT9NMU1 |
| 3000000 | ATLINE1A |
| 4000000 | ATENSPM8 |
| 5000000 | ATENSPM9 |
| 6000000 | ATENSPM4 |
| 7000000 | ATENSPM5 |
| 8000000 | ATENSPM6 |
| 9000000 | ATENSPM7 |
| 10000000 | ATENSPM1 |
| 11000000 | ATENSPM2 |
| 12000000 | ATENSPM3 |
| 13000000 | VANDAL20 |
| 14000000 | ATTIRX1D |
| 15000000 | ATTIRX1C |
| 16000000 | ATHILA |
| 17000000 | ATCOPIA28 |
| 18000000 | ATCOPIA29 |
| 19000000 | ATCOPIA26 |
| 20000000 | ATCOPIA27 |
| 21000000 | ATCOPIA24 |
| 22000000 | ATCOPIA25 |
| 23000000 | ATCOPIA22 |
| 24000000 | ATCOPIA23 |
| 25000000 | ATCOPIA20 |
| 26000000 | ATCOPIA21 |
| 27000000 | VANDALNX1 |
| 28000000 | ATHPOGO |
| 29000000 | VANDAL17 |

## Notes

### Unique Read Identifiers

SWIF-TE uses read identifiers to associate genome and TE alignments. Therefore, each sequencing read must have a unique identifier.

If necessary, FASTQ read identifiers can be renamed using the following command:

```bash
awk 'NR % 4 == 1 {print "@read_" ++n; next}
     NR % 4 == 3 {print "+"; next}
     {print}' input.fastq > input_renamed.fastq
```

Perform read renaming before alignment to ensure consistent identifiers between the genome-aligned and TE-aligned SAM files.

When combining paired-end reads, rename reads after concatenation to ensure that identifiers are unique across both read sets.

## Limitations

- SWIF-TE was primarily developed for single-end Illumina short-read data.
- Paired-end reads can be processed as independent single-end reads, but paired-end relationships are not explicitly utilized.
- Detection accuracy is influenced by sequencing depth, read length, alignment quality, and TE library completeness.
- Repetitive genomic regions may introduce ambiguity in insertion position and TE identity.
- Parameter selection can influence the balance between precision and sensitivity.
- Predicted TE insertions represent candidate insertion events and may require additional validation.

SWIF-TE prioritizes computational efficiency, and users should consider the trade-offs between runtime, memory usage, precision, and sensitivity when selecting a TIP detection tool.

## License

SWIF-TE is distributed under the [MIT License](LICENSE).

The MIT License permits the use, modification, and redistribution of the software, including commercial use, provided that the original copyright and license notices are retained.

SWIF-TE is provided "as is", without warranty of any kind. See the [LICENSE](LICENSE) file for the full license text and applicable terms.

### Third-Party Dependencies

Third-party software and runtime libraries are subject to their respective licenses.

- **libunwind:** A runtime library that may be required to execute the precompiled SWIF-TE application. See the [libunwind project](https://github.com/libunwind/libunwind) for licensing information.
- **Xojo:** The programming language and development environment used to develop SWIF-TE. The Xojo development environment and associated runtime libraries are subject to their applicable licensing and redistribution terms.
- **Bowtie2:** Used to generate input alignments and distributed independently under its own license.
- **Trimmomatic:** An optional read-processing tool distributed independently under its own license.

The SWIF-TE MIT License does not supersede the licensing terms of third-party software or libraries.

## Support and Feedback

For questions, bug reports, or feature requests, please submit an issue through the [GitHub Issues page](https://github.com/HirschLabUMN/SWIFTE/issues).

Alternatively, contact Claire Menard at menar060@umn.edu.

When reporting an issue, please include:

- SWIF-TE version
- Operating system
- Command used
- Relevant error messages
- Input file characteristics

## Development and Contributors

SWIF-TE was developed through a collaborative effort involving software development, algorithm design, benchmarking, and biological evaluation.

- **Adrian Platts:** Software development and algorithm implementation.
- **Claire Menard:** Software benchmarking, performance evaluation, biological analysis, and manuscript preparation.

We thank Nathan Catlin and all other collaborators who contributed to the development, testing, and evaluation of SWIF-TE.
