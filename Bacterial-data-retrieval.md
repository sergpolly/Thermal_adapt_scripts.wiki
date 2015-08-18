Bacterial data is retrieved from NCBI FTP-resource:[ `ftp://ftp.ncbi.nih.gov/refseq/release/bacteria/`]( ftp://ftp.ncbi.nih.gov/refseq/release/bacteria/)

Extensive description of the RefSeq database and the purpose of its existence can be found [here](http://www.ncbi.nlm.nih.gov/refseq/) or [here](http://www.ncbi.nlm.nih.gov/books/NBK21091/). The second link is book that describes the ways one can access FTP along with the available options. We used the release option to download the full collection of annotated bacterial genomes in a flat multi-file format, that can be further indexed using BioPython.

1. Fetching entire RefSeq release for bacteria:
using linux command line, execute following command in the desired location:
`wget -r --ftp-user=anonymous --ftp-password=email@server.com ftp://ftp.ncbi.nih.gov/refseq/release/bacteria`
it might take a while, so you can wrap that command in `nohup ... &`, to make run in background and detach from the terminal. Tips on using wget are [here](http://www.cyberciti.biz/faq/wget-recursive-download-command/), and [here](http://superuser.com/questions/522867/wget-for-ftp-using-a-password-containing). NCBI username and password example is [here](http://www.ncbi.nlm.nih.gov/Sequin/download/seq_ftp_download.html).

2. Once gigabytes of data have been downloaded, you can organize them to comply with other processing scripts.
All further processing relies on just 2 types of files: `genomic.gbff` and `genomic.fna`, where first ones are GenBank files with annotated genomes, however they are lacking actual genomic-nucleotide sequence most of the time. That is why we need the second type of files `genomic.fna`, that stores exactly the FASTA formatted genomic-nucletide sequences. Provided analysis scripts assume that these two types of files are separated in different folders, unpacked and inventoried. To accomplish this one can mkdir 2 folders somewhere and copy corresponding file types there. Once all set, launch unpacking command `tar -xzf .` inside each folder. Next, create inventory files in each folder: `ls|grep gbff > genbank.inventory` and  `ls|grep fna > nucfasta.inventory` respectively.

