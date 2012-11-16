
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

## Instructions on package installation
We will first create a folder for SPADA packages:

    $ pwd
    /home/msi/zhoup
    $ mkdir spada_soft
    $ cd spada_soft

### HMMER

    wget http://selab.janelia.org/software/hmmer3/3.0/hmmer-3.0-linux-intel-x86_64.tar.gz 
    tar xzf hmmer-3.0-linux-intel-x86_64.tar.gz
    cd hmmer-3.0-linux-intel-x86_64
    ./configure --prefix=/home/msi/zhoup/spada_soft/hmmer
    make
    make install

Set the `HMMER` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/hmmer`.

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

