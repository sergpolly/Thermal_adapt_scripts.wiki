1.  Fully automatic data extraction for Archaea is not feasible at the moment (using BioProject db as the starting point is pending). Instead, we have a manually curated database for environmental features of ~269 archaeal species (Konstantin's database with the google-powered fetching), and use this database as the starting point. `termoprop.txt` is the database dump with taxonomy data, organism names and their environmental temperatures.

2.  Secondly, we fetch the summary for the archaeal GenBank data available from NCBI ftp: `ftp.ncbi(.nml???).nih.gov/genomes/genbank/archaea/assembly_summary.txt`, saved as `assembly_summary_arch_ncbi.txt`.
NCBI ftp can be entered `ftp anonymous@ftp.ncbi.nih.gov`, then traversed using `cd` and `ls` commands, and then, once in `/genomes/genbank/archaea/`, summary file can be fetched using `get assembly_summary.txt` command.

3.  Once we have these 2 pieces of data in place, we match them using `extract_asm_termo.py` script, which is a bit ugly written (going through multiple combinations of genome statuses and things like that). This script will match genomic data from assembly summary with the organisms in the database dump, and will output `assembly_topt.dat`, which is the reduced copy of `assembly_summary_arch_ncbi.txt` only with the rows matching organisms in `termoprop.txt`, and one extra column with `OptimumTemperature`. One more output file is `ftp_request.dat`, which is just a plain list of ftp-addresses of the matched genomic assemblies. The whole thing can be fetched using: `wget -b -r --user=anonymous --password=xxx@server.edu -i ftp_request.dat`. It takes a while apparently. Try separate requests instead of `-i` option, as it might be speedier. 

4. Once assemblies are downloaded, we unpack them using `unzip_selected_files.py`. Script unpacks genbank files `*.gbff` with the presumably annotated genomes (or genomic contigs) and genomic fasta files `*.fna`, in case corresponding nucleotides are missing from the genbank files. Script leaves the folder structure of the `path/ftp.ncbi.nlm.nih.gov/genomes/all` unchanged.

5.  Once genomic data is unpacked, we are trying to asses quality of the genomes, filtering short assemblies or ones that lack annotation. As archaea data are much more scarce, we are trying to keep as much genomic data as possible. So, instead of keeping just complete genomes (as in the case with Bacteria), we are keeping all annotated contigs with more than 600 annotated CDSs. 600 CDSs is ultimately the only criteria that is applied to the assemblies described in `assembly_opt.dat` file. If a piece of genomic data (SeqRecord speaking BioPython language) is identified as plasmid, it is entirely excluded from the analysis (both CDS and genome length counting). It is important technical note here, that the majority of the archaeal assemblies are sets of SeqRecords, rather than one big SeqRecord per each assembly/organism as in the case of Bacteria. Script `genbank_compliance_check.py` does all the work and it generates a summary file `summary_organisms_interest.dat` that lists only relevant (of interest) assembly accession indices (~223 as of October 2015).


TODO:

6. given the formulated summary of interesting organisms/assemblies we can go ahead and perform simple proteome-level analysis.

7.  Out ultimate goal is to get to something like `complete_CDS.dat` as in bacterial case, so that we can unify and streamline at least out analysis pipelines ...



