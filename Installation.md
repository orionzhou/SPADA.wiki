## Dependencies
SPADA is dependent on a list of open source packages:
 * Required packages
   * HMMER v3.0 http://hmmer.janelia.org
   * ClustalO v1.1.0 http://www.clustal.org/omega/
   * Augustus v2.6.1 http://bioinf.uni-greifswald.de/augustus/
   * GNU Parallel http://www.gnu.org/software/parallel/
   * SignalP v4.0 http://www.cbs.dtu.dk/services/SignalP/versions.php
   * GeneWise http://www.ebi.ac.uk/Tools/Wise2/
   * SplicePredictor 2012.8.16 http://brendelgroup.org/bioinformatics2go/SplicePredictor.php 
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
We will first create a folder for the required packages:

    mkdir /home/msi/zhoup/spada_soft
    cd /home/msi/zhoup/spada_soft

### HMMER

    cd /home/msi/zhoup/spada_soft
    wget http://selab.janelia.org/software/hmmer3/3.0/hmmer-3.0-linux-intel-x86_64.tar.gz 
    tar xzf hmmer-3.0-linux-intel-x86_64.tar.gz
    cd hmmer-3.0-linux-intel-x86_64
    ./configure --prefix=/home/msi/zhoup/spada_soft/hmmer
    make
    make install

Finally, set the `HMMER` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/hmmer`.

### ClustalO
ClustalO is dependent on [argtable2](http://argtable.sourceforge.net/), so we need to install this package first:

    cd /home/msi/zhoup/spada_soft
    wget http://prdownloads.sourceforge.net/argtable/argtable2-13.tar.gz
    tar xzf argtable2-13.tar.gz
    cd argtable2-13
    ./configure --prefix=/home/msi/zhoup/spada_soft/argtable
    make
    make install

Next, we can proceed to install ClustalO:

    cd /home/msi/zhoup/spada_soft
    wget http://www.clustal.org/omega/clustal-omega-1.1.0.tar.gz
    tar xzf clustal-omega-1.1.0.tar.gz
    cd clustal-omega-1.1.0
    ./configure CFLAGS='-I/home/msi/zhoup/spada_soft/argtable/include' LDFLAGS='-L/home/msi/zhoup/spada_soft/argtable/lib' --prefix=/home/msi/zhoup/spada_soft/clustalo
    make
    make install

Finally, set the `ClustalO` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/clustalo`.

### Augustus

    cd /home/msi/zhoup/spada_soft
    wget http://bioinf.uni-greifswald.de/augustus/binaries/augustus.2.6.tar.gz
    tar xzf augustus.2.6.tar.gz
    cd augustus
    make

Finally, set the `Augustus` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/augustus`.

### GNP Parallel

    cd /home/msi/zhoup/spada_soft
    wget http://ftp.gnu.org/gnu/parallel/parallel-latest.tar.bz2
    tar jxf parallel-latest.tar.bz2
    cd parallel-2014XXXX
    ./configure --prefix=/home/msi/zhoup/spada_soft/parallel
    make
    make install

Finally, set the `Parallel` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/augustus`.

### SignalP
The SignalP (v4.0) package will be sent to you in email after online registration. Suppose the package has been extracted to `spada_soft/signalp-4.0` and licence file placed under the package directory.

    cd /home/msi/zhoup/spada_soft/signalp-4.0

No need to compile since SignalP is written in Perl, but you do need to change an environmental variable: just open the "signalp" file using VI or any text editor, and edit the value in line 13 to reflect the actual path of SignalP:

    13     $ENV{SIGNALP} = '/usr/cbs/bio/src/signalp-4.0';

change to:

    13     $ENV{SIGNALP} = '/home/msi/zhoup/spada_soft/signalp-4.0';

Finally, set the `SignalP` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/signalp-4.0`.

### GeneWise

    cd /home/msi/zhoup/spada_soft
    wget ftp://ftp.ebi.ac.uk/pub/software/unix/wise2/wise2.2.0.tar.gz
    tar xzf wise2.2.0.tar.gz
    cd wise2.2.0

    cd src
    mv HMMer2/sqio.c HMMer2/sqio.c.bak
    sed 's/getline/getline_new/' HMMer2/sqio.c.bak > HMMer2/sqio.c

    make all
    mv bin ../

Finally, set the `GeneWise` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/wise2.2.0`.

### SplicePredictor

    cd /home/msi/zhoup/spada_soft
    wget http://www.brendelgroup.org/bioinformatics2go/Download/GeneSeqer-8-16-2012.tar.gz
    tar xzf GeneSeqer-8-16-2012.tar.gz
    cd GENESEQER/src
    make linux

Finally, set the `SplicePredictor` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/GENESEQER`.

### trimAl

    cd /home/msi/zhoup/spada_soft
    git clone git://github.com/scapella/trimal.git trimal
    cd trimal/source
    make
    mkdir ../bin
    cp trimal readal statal ../bin

Finally, set the `trimAl` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/trimal`.

### GeneMark.hmm
Go to the GeneMark website and fill the registration forms, download and extract the package to `/home/msi/zhoup/spada_soft`, also put the license file in this directory.

    cd /home/msi/zhoup/spada_soft
    tar xzf genemark_hmm_euk.linux_64.tar.gz
    cd genemark_hmm_euk.linux_64

Finally, set the `GeneMark` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/genemark_hmm_euk.linux_64`.

### GlimmerHMM

    cd /home/msi/zhoup/sada_soft
    wget ftp://ftp.cbcb.umd.edu/pub/software/glimmerhmm/GlimmerHMM-3.0.1.tar.gz
    tar xzf GlimmerHMM-3.0.1.tar.gz
    cd GlimmerHMM/sources
    make
    cp glimmerhmm ../bin

Finally, set the `GlimmerHMM` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/GlimmerHMM`.

### GeneID

    cd /home/msi/zhoup/spada_soft
    wget ftp://genome.crg.es/pub/software/geneid/geneid_v1.4.4.Jan_13_2011.tar.gz
    tar xzf geneid_v1.4.4.Jan_13_2011.tar.gz
    cd geneid
    make

Finally, set the `geneid` variable in SPADA configuration file to `/home/msi/zhoup/spada_soft/geneid`.

## Installing SPADA
SPADA is hosted in GitHub and can be checked out using `git`:

    cd /home/msi/zhoup/spada_soft
    git clone https://github.com/orionzhou/SPADA.git spada

To pull the latest changes in the source code:

    cd /home/msi/zhoup/spada_soft/spada
    git pull

To revert to a previous version of SPADA, you need to have a 'version identifier' (SHA commit hash). For example, to revert to the latest stable release of SPADA:

    cd /home/msi/zhoup/spada_soft/spada
    git checkout 6cfeb340e9c6312df8adefbca938ae4e41cf2e02

Version histories of SPADA can be found [here](https://github.com/orionzhou/SPADA/commits/master).

Now you can read the [Usage](Usage) page.