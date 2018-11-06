Welcome to the Free-e-books-by-Municipal-Library-in-Prague wiki!

## Acknowledgement
I am obliged to give my thanks to Vojtěch Vojtíšek from [Municipal Library in Prague](https://www.mlp.cz), who gave me information about these e-books and how to access them.
Big thanks also to Mark Phillipd vphill, who wrote [pyoaiharvester](https://github.com/vphill/pyoaiharvester) used in this process.

## Introduction
[Municipal Library in Prague](https://www.mlp.cz) is a publisher of e-books available freely from their website. As to current date (Nov. 11 2018), they offer more than 1300 titles in various formats friendly to e-book readers (devices) like epub, pdf, prc and others. 
Most of these titles are of fanatsy genre, including classic Czech and world writers in new (e-)edition, as well as works by current, rather less known authors. In the collection, one can find fairy-tailes, comics, horrors, fantasy, travellogues as well as factual books.

This collection is described in Municipal Library in Prague catalogue and can be downloaded using OAI-PMH protocol from URL:
`http://web2.mlp.cz/cgi/oai?verb=ListRecords&set=ebook&metadataPrefix=marc21`
However, this set "ebook" contain all e-books in the catalogue. The result must be than filter to record with publisher "Municipal Library in Prague" ("Mestska knihovna v Praze") or alike to get this collection of free e-books.

## Harvest and import to ALEPH
Main script for harvesting, processing and import is *eknihy_mlp_harvest.csh*, which uses the script *pyoaiharvester* for OAI-PMH harvesting. Download and save these files somewhere on server to your directory with custom scripts, might in special subdirectory. After first run, two new subdirectories will be created there: ./log with log files and ./data with harvested data.

Edit the script `eknihy_mlp_harvest.csh` and modify general parameters in lines 26-36 according to your system state:
    `#uvodni parametry`

    `set bib_base="XXX01" #ALEPH target BIB base, uppercase`

    `set oai_url='http://web2.mlp.cz/cgi/oai' #OAI address, no change needed`

    `set oai_set="ebook" #set for harvesting, no change needed`

    `set oai_format="marc21" #metadata format, resp. metadataPrefix for OAI harvesting, no change needed`

    `set script_home_dir="/exlibris/aleph/matyas/eknihy_mlp" #directory, where this script is stored and where also a file eknihy_mlp_harvest.last_harvest with last harvest timestamp is looked for when actualising collection`

    `set saxon_path='/exlibris/product/saxon/saxon9he.jar' #path and filename to Saxon. Minimal version is Saxon 9 HE`

    `set bas_field_value='MKPfree' #value that is inserted to records to BAS fields. Can be used for filtering these record or creating logical base from them`

    `set admin_email='aleph.administrator@library.com' #if set, import results and errors are set to this address`

    `set cataloger_email='cataloguer@library.com' #if set, short results (not log) and new records are send to this address`

    `#konec parametru k nastaveni`

The script `eknihy_mlp_harvest.csh` can be run in two or three modes:
1. Full harvest - run it with argument "full" : `./eknihy_mlp_harvest.csh full`
2. Update
    i. since last update, when timestamp of last update is stored and looked for in file `eknihy_mlp_harvest.csh`. Run the script with no argument: `./eknihy_mlp_harvest.csh full`
    ii. since any date - run the script with argument "akt" and date YYYY-MM-DD : `./eknihy_mlp_harvest.csh akt yyyy-mm-dd`






Workflow of the script
Schedule of running
Dependencies, requirements
Author