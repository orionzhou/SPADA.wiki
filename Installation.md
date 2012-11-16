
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
    cd ../

Set the `HMMER` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/hmmer`.

### ClustalO
ClustalO is dependent on [argtable2](http://argtable.sourceforge.net/), so we need to install this package first:

    wget http://prdownloads.sourceforge.net/argtable/argtable2-13.tar.gz
    tar xzf argtable2-13.tar.gz
    cd argtable2-13
    ./configure --prefix=/home/msi/zhoup/spada_soft/argtable
    make
    make install
    cd ../

Next, we can proceed to install ClustalO:

    wget http://www.clustal.org/omega/clustal-omega-1.1.0.tar.gz
    tar xzf clustal-omega-1.1.0.tar.gz
    cd clustal-omega-1.1.0
    ./configure CFLAGS='-I/home/msi/zhoup/spada_soft/argtable/include' LDFLAGS='-L/home/msi/zhoup/spada_soft/argtable/lib' --prefix=/home/msi/zhoup/spada_soft/clustalo
    make
    make install
    cd ../

Finally, set the `ClustalO` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/clustalo`.

### Augustus

    wget http://bioinf.uni-greifswald.de/augustus/binaries/augustus.2.6.tar.gz
    tar xzf augustus.2.6.tar.gz
    cd augustus
    make
    cd ../

Finally, set the `Augustus` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/augustus`.

### SignalP
The SignalP (v4.0) package will be sent to you in email after online registration. Suppose the package has been extracted to `spada_soft/signalp-4.0` and licence file placed under the package directory.

    cd /home/msi/zhoup/spada_soft/signalp-4.0

No need to compile since SignalP is written in Perl, but you do need to change an environmental variable: just open the "signalp" file using VI or any text editor, and edit the value in line 13 to reflect the actual path of SignalP:

    13     $ENV{SIGNALP} = '/usr/cbs/bio/src/signalp-4.0';

change to:

    13     $ENV{SIGNALP} = '/home/msi/zhoup/spada_soft/signalp-4.0';

Finally, set the `SignalP` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/signalp-4.0`.

    cd ../


### GeneWise

    wget ftp://ftp.ebi.ac.uk/pub/software/unix/wise2/wise2.2.0.tar.gz
    tar xzf wise2.2.0.tar.gz
    cd wise2.2.0

    cd src
    mv HMMer2/sqio.c HMMer2/sqio.c.bak
    sed 's/getline/getline_new/' HMMer2/sqio.c.bak > HMMer2/sqio.c

    make all
    mv bin ../
    cd ../../

Finally, set the `GeneWise` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/wise2.2.0`.

### SplicePredictor

    tar xzf GeneSeqer-10-8-08.tar.gz
    cd GENESEQER/src
    make linux
    cd ../../

Finally, set the `SplicePredictor` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/GENESEQER`.

### trimAl
### GeneMark.hmm
### GlimmerHMM
### GeneID

## Installing SPADA

