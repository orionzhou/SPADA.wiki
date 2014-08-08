## Configuration
General usage:

    zhoup@node1083> spada.pl -h
    Usage:
      spada.pl [-help] [options...]

      Options:
        -h (--help)    brief help message
        -c (--cfg)     config file
                         defaut: 'cfg.txt'
        -d (--dir)     SPADA output directory
                         defaut: 'spada.crp.test'
        -p (--hmm)     directory with profile alignments and HMM files
                         defaut: 'hmm.crp'
        -f (--fas)     genome sequence (FASTA) file
                         defaut: 'test/01_refseq.fas'
        -g (--gff)     gene annotation file (GFF3 format, not required)
                         defaut: ''
        -o (--org)     organism: this tells GeneMark / GlimmerHMM / GeneID
                         which *.mod / training dir / *.param file to use
                         supported: 'Athaliana', 'Mtruncatula', 'Osativa'
                         defaut: 'Athaliana'
        -s (--sp)      if set, predictions without signal peptide are filtered
                         default: TRUE
        -e (--evalue)  E-value threshold
                         default: 0.001
        -t (--threads) threads (precessors) to use
                         default: 1
        -m (--method)  gene prediction programs to run (semicolon-seperated)
                       supported:
                         'Augustus_evidence', 'GeneWise_SplicePredictor',
                         'Augustus_de_novo', 'GeneMark', 'GlimmerHMM', 'GeneID'
                       default: 'Augustus_evidence;GeneWise_SplicePredictor'

A sample configuration file **cfg.txt** has also been provided in the program directory, you need to specify the paths of installed packages:

    ##########  motif mining  ##########
    # hmmsearch binary (hmmserach) should locate in {HMMER}/bin
    HMMER = /home/youngn/zhoup/spada_soft/hmmer
    # ClustalO (clustalo) binary should locate in {ClustalO}/bin
    ClustalO = /home/youngn/zhoup/spada_soft/clustalo
    # trimal binary (trimal) should locate in {trimAl}/bin
    trimAl = /home/youngn/zhoup/spada_soft/trimal
    # GNU Parallel binary (parallel) should locate in {Parallel}/bin
    Parallel = /home/youngn/zhoup/spada_soft/parallel
    
    ##########  model prediction  ##########
    # gene prediction programs to run, seperated by semicolons
    # can be overwritten by '-method' command line argument
    methods = Augustus_evidence;GeneWise_SplicePredictor
    #methods = Augustus_evidence;GeneWise_SplicePredictor;Augustus_de_novo;GeneMark;GlimmerHMM;GeneID
    
    # augustus binary (augustus) should locate in {Augustus}/bin
    # config diretory shold be {Augustus}/config
    Augustus = /home/youngn/zhoup/spada_soft/augustus
    # genewise binary (genewise) should locate in {GeneWise}/bin
    GeneWise = /home/youngn/zhoup/spada_soft/wise2.2.0
    # SplicePredictor binary (SplicePredictor) should locate in {SplicePredictor}/bin
    SplicePredictor = /home/youngn/zhoup/spada_soft/GENESEQER
    # GeneMark binary (gmhmme3) and MOD files (a_thaliana.mod) should locate in {GeneMark}
    GeneMark = /home/youngn/zhoup/spada_soft/genemark_hmm_euk.linux_64
    # GlimmerHMM binary (glimmerhmm) should locate in {GlimmerHMM}/bin
    # training directory locate in {GlimmerHMM}/trained_dir
    GlimmerHMM = /home/youngn/zhoup/spada_soft/GlimmerHMM
    # GeneID binary (geneid) should locate in {GeneID}/bin
    # parameter files should locate in {GeneID}/param
    GeneID = /home/youngn/zhoup/spada_soft/geneid
    
    ##########  model evaluation  ##########
    # signalp script (signalp) should locate in {SignalP}
    # required if eval_sp is set to 1
    SignalP = /home/youngn/zhoup/spada_soft/signalp-4.0

## Preparing search HMM profiles

### Using pre-built CRP profiles
HMMs for all plant CRPs are included in the package (located in `${SPADA_SRC_DIR}/hmm.crp`): just set the `${SPADA_HMM_DIR}` variable in SPADA config file to point to this directory.

### Building your own profile alignments
SPADA also works with your own alignments of interest. To use this functionality, you need to prepare one or more multiple sequence alignment files in [ALN/ClustalW format](http://www.ebi.ac.uk/2can/tutorials/formats.html#aln). Specifically, the first line of the file must look like

    CLUSTAL W (1.82) multiple sequence alignment

or

    CLUSTAL O(1.1.0) multiple sequence alignment

If your alignment file is in a different format, such as "MSF" or "stockholm" file downloaded from Pfam, you can convert it to ALN format using the binary `seqret` in the [EMBOSS package](http://emboss.sourceforge.net/apps/release/6.1/emboss/apps/seqret.html):

    seqret -sformat1 msf -osformat2 aln -sequence PF00538_seed.txt -outseq PF00538.aln

Now suppose you have the ALN file(s) in directory _${DIR_ALN}_, and want the script to generate output files in `${SPADA_HMM_DIR}`:

    cd /home/msi/zhoup/spada_soft/spada
    perl build_profile.pl --aln ${DIR_ALN} --hmm ${SPADA_HMM_DIR} --cfg cfg.txt

This will build a new HMM profile for each alignment file in `${DIR_ALN}`, the resulting HMMs will be found in `${SPADA_HMM_DIR}/15_hmm`, and a merged HMM is `${SPADA_HMM_DIR}/21_all.hmm`.

Note that you need to have `trimAl`, `ClustalO` and `HMMER` installed in order to run `build_profile.pl`.

## Prepare genome sequence and annotation files
To run the pipeline we first need a genome sequence file in FASTA format and an annotation file in GFF3 format (optional). 

Two test files are included in the source code distribution:
 * `${SPADA_SRC_DIR}/test/01_refseq.fa`
 * `${SPADA_SRC_DIR}/test/51_gene.gff`

You can also manually download these files for a given plant genome from [phytozome](ftp://ftp.jgi-psf.org/pub/JGI_data/phytozome/v8.0/) or other websites.

If your genome sequence file contains non-standard DNA characters (i.e., [^ATCGN]), you can first run the script `seq.check.pl` (included in the source code distribution), which replaces all non-standard DNA characters with 'N's:

    cd /home/msi/zhoup/spada_soft/spada
    perl seq.check.pl -i OLD_FASTA -o NEW_FASTA

If your annotation file are not in standard GFF3 format, you should run the script `formatGff.pl` to convert it into SPADA-acceptable GFF3 format:

    cd /home/msi/zhoup/spada_soft/spada
    perl formatGff.pl --opt phytozome -i PATH_PHYTOZOME_GFF3 -o PATH_OUT_GFF3

Finally, set the `SPADA_FAS` (and `SPADA_GFF`, which is optional) variable(s) in `conf.txt`, or specify them using command line arguments `--fas` and `--gff`. E-value cutoff (default: 0.001) could be overridden using the `--evalue` argument.

## Run the pipeline
Go to the source code directory and run the program using test data:

    cd /home/msi/zhoup/spada_soft/spada
    perl spada.pl --cfg cfg.txt \
      --dir spada.crp.test \
      --hmm hmm.crp \
      --fas test/01_refseq.fa \
      --gff test/51_gene.gff \
      --org Athaliana \
      --sp \
      --threads 4

## Output
 * `${SPADA_OUT_DIR}/31_model_evaluation/61_final.gff`: gene model prediction file in GFF3 format
 * `${SPADA_OUT_DIR}/31_model_evaluation/61_final.tbl`: TAB-delimited gene model prediction file, columns include `id`, `family`, `chr`, `beg`, `end`, `strand` and `sequence`.
 * `${SPADA_OUT_DIR}/31_model_evaluation/91_compare.tbl`: comparison table comparing the predicted models with existing gene annotation (`${SPADA_GFF}`), with the following fields:
   * `id`: query gene id
   * `gene`: hit gene id
   * `tag`: 1 (query and hit are exactly the same), 2 (partial overlap between query and hit model, same reading frame), 7 (partial overlap between query and hit model, different reading frame), 8 (no overlap between query and hit in their CDS regions), 9 (no overlap between query and hit - i.e., cannot find a hit model overlapping with the query)
   * `lenO` / `len1` / `len2`: overlapping / query-specific / hit-specific length
 * `${SPADA_OUT_DIR}/31_model_evaluation/81_aln/`: directory containing multiple sequence alignment of predicted models for each family