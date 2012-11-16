<a name="top" />
Welcome to the SPADA wiki!

# Introduction
SPADA is a computational pipeline that, provided a multiple sequence alignment for an interested gene/protein family, identifies all members of this family in a target genome sequence. This pipeline comes with manually-curated protein sequence alignments for all Cysteine-Rich Peptides family in plant genomes.

On the other hand, SPADA can also be used to work with alignments of any protein family. Technically, this pipeline is a general homology-based gene finder program with specifically enhanced power in detecting and identifying the gene structure for single- or two-exon proteins with a leading signal peptide.

# Installation
## Dependencies
SPADA is dependent on a list of open source packages:
 * Required packages
   * HMMER v3.0 http://hmmer.janelia.org
   * ClustalO v1.1.0 http://www.clustal.org/omega/
   * Augustus v2.6.1 http://bioinf.uni-greifswald.de/augustus/
   * SignalP v4.0 http://www.cbs.dtu.dk/services/SignalP/versions.php
   * GeneWise http://www.ebi.ac.uk/Tools/Wise2/
   * SplicePredictor 2010.08.08 http://deepc2.psi.iastate.edu/cgi-bin/sp.cgi
 * Required perl modules
   * Bioperl
   * Log::Log4perl
   * Data::Table
   * List::MoreUtils
   * Time::HiRes
   * Data::Dumper
   * Clone
   * Graph
 * Optional packages (optional packages are used for comparing performances among different prediction algorithms only, not required to run the SPADA pipeline) 
   * trimAl v1.4 http://trimal.cgenomics.org/
   * GeneMark.hmm for eukaryotic http://exon.gatech.edu
   * GlimmerHMM v3.0.1 http://www.cbcb.umd.edu/software/GlimmerHMM/
   * GeneID v1.4.4 http://genome.crg.es/software/geneid/index.html#code

[back to top](#top)

## Instructions on package installation
We will first create a folder for SPADA packages:

    $ pwd
    /home/msi/zhoup
    $ mkdir spada_soft
    $ cd spada_soft

### HMMER
### ClustalO
### Augustus
### SignalP
### GeneWise
### SplicePredictor
### trimAl
### GeneMark.hmm
### GlimmerHMM
### GeneID
## Installing SPADA
# Configuration
# Running
## Preparing search HMM profiles
## Prepare genome sequence and annotation files
## Run the pipeline
# Output
# Performance
# Trouble shooting & Issues