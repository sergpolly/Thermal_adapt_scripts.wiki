Welcome to the Thermal_adapt_scripts wiki!

This is just a collection of Python scripts that we used to perform bioinformatics analysis for _"Thermal adaptation in prokaryotes paper"_.
Scripts are slightly different for Bacterial and Archaeal domains, as we collected data differently for these groups.
There are lots of fully sequenced and annotated bacterial species, allowing for fully automated processing of the NCBI databases.
However, archaeas are significantly less represented in the NCBI, forcing us to use more manual data searching, specifically concerning environmental temperatures retrieval.

Bacterial data retrieval & processing is described in details [here](https://github.com/sergpolly/Thermal_adapt_scripts/wiki/Bacterial-data-retrieval)

Archaeal data retrieval & processing is described [here](https://github.com/sergpolly/Thermal_adapt_scripts/wiki/Archea)


Codon shuffling bootstrap to be described [here](https://github.com/sergpolly/Thermal_adapt_scripts/wiki/Codon-shuffling-bootstrap)



TODO: maybe ... Create sepaeate archaeal/bacterial data retrieval predictions and merge data processing together...

Use `pandas.set_option('display.max_columns', 7)` when interactively playing with data in iPython, it'll make print DataFrame with more columns ... 