Figure plotting scripts mostly have self-explanatory file names, but there are some caveats:
`brooms_MJ99_Argentina_bootstrap.py` and `brooms_MJ99_Argentina.py` produces a plethora of figures involving simulated data (and simulated bootstrap in the first case). Both of these scripts accept CDS selection criteria, Organism selection criteria and the Kingdom, e.g. `all all arch` or `can trop bact`, see the code for all options. Both of these require pre-calculated experimental vectors for mesophiles, thermophiles, slopes, etc., file naming is special, defined by the function in the source code. Simulated data stored elsewhere `protein_design/the_simulation`. Figures produced are: `Fig.3`, `Fig.4`, `Fig.5`(comes in 4 pieces, that can be "glued" by `DONE_Fig5_combined.sh` using [ImageMagick](http://www.imagemagick.org/script/index.php) ), `Fig.6`, `Fig.7`(_only simulation part. exp part and gluing-script to be written_), `Supp.Fig.6`, `Supp.Fig.7`.

`extract_thermal_slopes.py` was separated from Figure 2 plotting (previously combined in `OLD_extract_thermal_slopes_Fig2.py`) and simply produces several summary files containing exp_M,exp_T,exp_A,exp_D values for 20 amino acids and different combinations of CDS selection and organismal selection criteria, e.g. `exp_MTAD_all_trop.bact.summary`. `DONE_MainFig2.py` finishes the job by plotting resulted 2X3 panel - `Fig.2`.

`get_values_paper.py` yields all the dataset-related numbers needed for the paper. Should be robust if launched in the existing environment, as it relies only on the raw "experimental"(dataset) data at specified locations for archaea and bacteria.

`SuppFig34.py` also relies on nothing but raw experimental data (pre-calculated CAI and Optimum Temperatures for entire organism lists). Should be robust, but takes a while to complete, as reading CAI/CDS data is time-consuming. Produces `Supp.Fig.3`(edit partaking organisms right in the code), `Supp.Fig.4`.

`MainFig7_costs.py` takes a kingdom as an command line argument (arch or bact), and generates simple plots for average metabolic costs by Akashi and average metabolic rates by Krick (Argentina). File names look like this one `exp_MTAD_all_all.arch.summary_Fig7_costs.pdf`. These pictures are further "glued" with `Fig7.arch.pdf` and `Fig7.bact.pdf` to form a `Figure7.pdf` using shell script `DONE_Fig7_combined.sh` (see [ImageMagick](http://www.imagemagick.org/script/index.php)).


test and describe `DONE_SuppFig12.py` - it's working fine as of January 2016, no command line arguments required.




TODO:
1. Calculations+plotting for Tr.Op. bootstrapping to be written(~ Supp.Fig.5):


Apparently `TODO_extract_thermal_slopes_BOOTSTRAP_PROTEINS.py` is a unified script to perform all bootstrap tests. Look up its `sys.argv`  required command line parameters and launch it accordingly. It generates data, not pictures(!), where data is essentially slopes of thermal adaptation for every amino acid for a given bootstrapped sample.

`TODO_compare_bootstrap_slopes.py` is the script that eats a pair of files with bootstrap results (presumably archaeal and bacterial), some reference value (observed R between thermal slopes of arch and bact) and picture filename. The script is dead simple and it plots histograms for all possible combinations of the provided bootstrap data.

`FigsToSuppText1.sh` is a script to generate all required pictured for the Supp Text S1

(PROBABLY DEPRECATED) TrOp bootstraps include simple TrOp-organisms assignment bootstraps, i.e. we randomly reassign a subset of organisms as TrOp, and repeat analysis. `TODO_Organism_subset_bootstrap_signifCAIsupport.py` is the closest script. `TODO_Optimal_orgs_bootstrap_proteinsCAIsupport.py` and `TODO_Overall_orgs_bootstrap_proteinsCAIsupport.py` are reshuffling some proteins internally, not sure if it is needed at this point...
