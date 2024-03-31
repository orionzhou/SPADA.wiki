after run the progress ,i got
##########  Pipeline successfully completed  ##########

while in command lines,
first 
"""
### working on GeneWise_SplicePredictor pipeline ###
[19:34:30] running genewise
/usr/bin/parallel -j 8 --no-notice < 03.cmds
Warning Error
        Unable to open gene.stat  as gene stats file
"""

after some repeat ,progress continue to work


"""
Fatal Error
        Could not build objects!
[19:34:35] building exon models

NOW EXECUTING:   /home/dr/spada_env/GeneSeqer-main/bin/SplicePredictor -s Arabidopsis -c -9 -p 5 -a 2546 -b 2698 -L /home/dr/SPADA-master/pop3/sppr_568.fas
Library file /home/dr/SPADA-master/pop3/sppr_568.fas has been opened for reading."""


Second in 
"""
[19:35:44] #####  Stage 4 [Model Evaluation & Selection]  #####
[19:35:44] extracting basic stats
[19:35:44] computing HMM alignment scores
/usr/bin/parallel -j 8 --no-notice < 03.cmds
[19:36:23] computing MSA scores
/usr/bin/parallel -j 8 --no-notice < 03.cmds
[21:03:34] assessing peptide scores
[21:03:34] assessing signalp scores
/usr/bin/parallel -j 8 --no-notice < 03.cmds
Segmentation fault (core dumped)
"""

when doing final "/usr/bin/parallel -j 8 --no-notice < 03.cmds", showed "Segmentation fault (core dumped)",
then progress successed.

"""[21:07:32] merging stats
[21:07:32] picking best alternative models
[21:07:32]       2390 /  3672 picked
[21:07:32] removing overlapping models
[21:07:32]       2352 /  2390 passed
[21:07:32] final filter:
[21:07:32]      Signal Peptide Present = 1
[21:07:32]      Complete ORF = 1
[21:07:32]      E value cutoff = 0.05
[21:07:32]      Alignment score cutoff = -1000
[21:07:32]          0 /  2352 passed
gtb2gff.pl -i 61_final.gtb -o 61_final.gff
0 genes : 0 models
[21:07:33] making sub-family alignments
gtb.cmp.pl -q 61_final.gtb -t /home/dr/SPADA-master/pop3/01_preprocessing/61_gene.gtb -o 9ompare.tbl
[21:07:35] ##########  Pipeline successfully completed  ##########
[21:07:35] time elapsed: 180.6 min
"""
i dont know which software is wrong ,ang why can i do the progress successed without no result?