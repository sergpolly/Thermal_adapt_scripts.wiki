 Supplementary figures 1 and 2 submitted after major revisions and reimplementations.

Sup.Figure 3 require some copy/paste from `extract_analyse_CAI.py` and `ArchNew/DONE_extract_analyse_CAI.py`. See comments  `OPTIONAL HISTOGRAM PLOTTING ...`. This involves distribution of CAI in the proteome and in the set of ribosomal genes for a given organism.


Figure plotting scripts mostly have self-explanatory file names, but there are some caveats:
`brooms_MJ99_Argentina_bootstrap.py` and `brooms_MJ99_Argentina.py` produces a plethora of figures involving simulated data (and simulated bootstrap in the first case). Both of these scripts accept CDS selection criteria, Organism selection criteria and the Kingdom, e.g. `all all arch` or `can trop bact`, see the code for all options. Both of these require pre-calculated experimental vectors for mesophiles, thermophiles, slopes, etc., file naming is special, defined by the function in the source code. Simulated data stored elsewhere `protein_design/the_simulation`. Figures produced are: `Fig.3`, `Fig.4`, `Fig.5`(comes in 4 pieces, that can be "glued" by `DONE_Fig5_combined.sh` using [ImageMagick](http://www.imagemagick.org/script/index.php) ), `Fig.6`, `Fig.7`(_only simulation part. exp part and gluing-script to be written_), `Supp.Fig.6`, `Supp.Fig.7`.

`extract_thermal_slopes.py` was separated from Figure 2 plotting (previously combined in `OLD_extract_thermal_slopes_Fig2.py`) and simply produces several summary files containing exp_M,exp_T,exp_A,exp_D values for 20 amino acids and different combinations of CDS selection and organismal selection criteria, e.g. `exp_MTAD_all_trop.bact.summary`. `DONE_MainFig2.py` finishes the job by plotting resulted 2X3 panel - `Fig.2`.


TODO:
(-1) Average experimental costs for Main Figure 7 are needed ...
(0) Decide particular panels for Supp Fig 1 and 2 ...
(1) Both calculations and plotting for Trans.Optimization bootstrapping to be written... (~ Supp.Fig.5)
(2) Cherry hypothesis check to be plotted nicely (~Supp.Fig. 8-10)...

