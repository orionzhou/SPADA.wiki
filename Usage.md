## Configuration
A sample configuration file **conf.txt** has been provided in the program directory, you need to specify the paths of installed packages, and in particular, the following variables:
 * `SPADA_SOURCE`: the path of the source code directory
 * `SPADA_DATA`: data directory for input and output files
 * `SPADA_PROFILE`: the directory containing profile alignments and HMM files, default value: `${SPADA_DATA}/profile` - need to copy `${SPADA_SOURCE}/profile` if using the pre-built alignments in the source directory
 * `SPADA_ORG`: organism name (required), defines the sub-directory under `SPADA_DATA`. Can be overwritten by command line argument `--org` (e.g., `--org Athaliana`)
 * `SPADA_FAS`: genome sequence file in FASTA format (required, default value:  `${SPADA_DATA}/${SPADA_ORG}/01_genome/01_refseq.fa`), can be overwritten by command line argument `--fas` (e.g., `--fas test/01_refseq.fa`)
 * `SPADA_GFF`: annotation file in GFF3 format (optional, default value: `${SPADA_DATA}/${SPADA_ORG}/01_genome/51_gene.gff`), can be overwritten by command line argument `--gff` (e.g., `--gff test/51_gene.gff`)

## Preparing search HMM profiles
HMMs for all plant CRPs are included in the package (located in _${SPADA_SOURCE}/profile_), just copy the entire directory to `${SPADA_PROFILE}` if you are only interested in the pre-built HMMs:

    mkdir -p ${SPADA_PROFILE}
    cp -r ${SPADA_SOURCE}/profile/* ${SPADA_PROFILE}

SPADA also works with your own alignments of interest. To use this functionality, you need to prepare one or more multiple sequence alignment files in [ALN/ClustalW format](http://www.ebi.ac.uk/2can/tutorials/formats.html#aln). Specifically, the first line of the file must look like

    CLUSTAL W (1.82) multiple sequence alignment

or

    CLUSTAL O(1.1.0) multiple sequence alignment

Copy the alignment files to directory _${SPADA_PROFILE}/11_aln_), then run the profile-building script:

    cd /home/msi/zhoup/spada_soft/spada
    perl build_profile.pl --cfg cfg.crp.txt

This will rebuild an HMM profile (overwriting existing ones) for each alignment file in _${SPADA_PROFILE}/11_aln_. New HMMs will be in _${SPADA_PROFILE}/15_hmm_, the merged HMM is _${SPADA_PROFILE}/21_all.hmm_.

Note that you need to have trimAl installed in order to run _build_profile.pl_.

## Prepare genome sequence and annotation files
To run the pipeline we first need a genome sequence file in FASTA format and an annotation file in GFF3 format (optional). 

Two test files are included in the source code distribution:
 * _${SPADA_SOURCE}/test/01_refseq.fa_
 * _${SPADA_SOURCE}/test/51_gene.gff_

You can also manually download these files for a given plant genome from [phytozome](ftp://ftp.jgi-psf.org/pub/JGI_data/phytozome/v8.0/) or other websites.

If your genome sequence file contains non-standard DNA characters (i.e., [^ATCGN]), you should first run the script *validate_dna_seq.pl* (included in the source code distribution), which replaces all non-standard DNA characters with 'N's:

    cd /home/msi/zhoup/spada_soft/spada
    perl validate_dna_seq.pl PATH_ORIGINAL_FASTA -o PATH_VALIDATED_FASTA

If your annotation file are not in standard GFF3 format, you should run the script *formatGff.pl* (also included in the source code distribution) to convert it into SPADA-acceptable GFF3 format:

    cd /home/msi/zhoup/spada_soft/spada
    perl formatGff.pl --opt phytozome -i PATH_PHYTOZOME_GFF3 -o PATH_OUT_GFF3

Finally, set the `SPADA_FAS` (and `SPADA_GFF`, which is optional) variable(s) in *conf.txt*, or specify them using command line arguments `--fas` and `--gff`. E-value cutoff (default: 0.001) could be overridden using the `--evalue` argument.

## Run the pipeline
Go to the source code directory and run the program using test data:

    cd /home/msi/zhoup/spada_soft/spada
    perl spada.pl --cfg cfg.crp.txt --org test --fas test/01_refseq.fa --gff test/51_gene.gff

## Output
 * _${SPADA_DATA}/${SPADA_ORG}/31_model_SPADA/61_final.gff_: gene model prediction file in GFF3 format
 * _${SPADA_DATA}/${SPADA_ORG}/31_model_SPADA/61_final.tbl_: TAB-delimited gene model prediction file, columns include *id*, *family*, *chr*, *start*, *end*, *strand* and *sequence*.
 * _${SPADA_DATA}/${SPADA_ORG}/31_model_SPADA/91_compare.tbl_: comparison table comparing the predicted models with existing gene annotation (_${SPADA_GFF}_), with the following fields:
  * `id`: query gene id
  * `gene`: hit gene id
  * `tag`: 1 (query and hit are exactly the same), 2 (partial overlap between query and hit model, same reading frame), 7 (partial overlap between query and hit model, different reading frame), 8 (no overlap between query and hit in their CDS regions), 9 (no overlap between query and hit - i.e., cannot find a hit model overlapping with the query)
  * `lenO` / `len1` / `len2`: overlapping / query-specific / hit-specific length
 * _${SPADA_DATA}/${SPADA_ORG}/31_model_SPADA/81_aln/_: directory containing multiple sequence alignment of predicted models for each family

