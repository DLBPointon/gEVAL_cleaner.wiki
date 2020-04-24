### 18 - 23/04/2020
Script is now working properly after failing during real world test. Issue was down to indentation as well as defining a variable of a series of variables before use:
```
test = value passed from argparse
of = value passed from previous regex
the = value passed from previous regex
variables = a variable due to change every iterable of this block.
inhere = file suffix
eg. var = {test}{of}{the}{variables}{inhere}
```

Using var would hardcode the strings (a variable needed to change) to the initial value of 0, and as this block controlled the naming of the files this would cause every new file to overwrite the previous.

Logging (previously option --debug) is now active at all times, the small inserts of:
```
if option.d:
    logging.debug('message')
```
would have added much unnecessary code, especially when the logs will be cleared by --clean if required.

Removed --time and --debug, time was an unnecessary addition and debug was referenced above.

Changes have been made to the documentation in regards to all changes.

### 10 - 17/04/2020
Use of nargs in argparse now allows for any number of data types as a work around of the all flag.

This also caused various changes with in the script to address the use of a list as an arg rather than a raw string.

Added a dedicated function for the handling of FTP, this removed some of the clutter in the main function and general code style.

Removed redundant code used for all flag.

Updated Actions to account for this change.

Code style updates.

The use of the nargs only applied to using the short FTP due to building the url.

Updates to README.

Updating the correct perl version for actions.



### 04/04/2020
Added ability to called script the name of an organism as long as it is called with a db suffix for example:
arabidopsis_thaliana+plants, organism_name+db_suffix.

Added FTPlib to add functionality to search through a ftp server for a specific file.

### 03/04/2020
Added new argparse functionality - positional arguments as well as optionals.

Added GitHub Actions for testing the code style as well as functionality of the script.

Changed code style to comply with the majority of pycodestyle and pylint.

Added wiki rather than a diary based on the README.md.

Added badges from the GitHub Actions to show test passes and fails.

Changes to the arguments passed to the seqclean script so that only .cdna.all.fa files are passed - stops spurious fails.

---- Above is work for a new version (Version 4)----

### 05/02/2020
Regex use has been corrected and now captured more data than previous - Issue #2

README generation has been improved by including the url of the data used in the running of the script - Issue #3

README.md updated.

### 04/02/2020
Removing changes for positional args for simplification.

Reversed as it broke the script.

Changed args for readme_jenny for simplification.

Removed specific naming of seqclean locations.

Removed dead code and scripts.

### 03/02/2020
Attempting to add positional args rather than relying on flags.

Abandoned due to the added complexity of multiple parsers to include positionals and optionals.

### 31/01/2020
Multi-run bug fixed

Issue due to script fracturing - where a command line arg is passed in script and the python script tries to continue before the completion of the command line arg.

Commit entries from another project under Update 2 were included but should be ignored.

Merge of the LoggingTest branch to main.

### 30/01/2020
Change of permissions.

### 29/01/2020
Script working.

Scans working directory for .clean file to then run that file through the entryfunction.

Script now accepts all 3 data types.

Added the Time module to allow for the directory scanning.

Confirmed working on all data types and with the file structure.

#### Update 2
Added regex options for metazoans and insects.

Corrected rm_redundants - addition of extensions and major simplification thanks to simplifying file structure.

Known Bugs:

For cdna files the script must be interrupted twice and then allowed to run, the cause is currently unknown.

Occasionally other data types will fail for no reason and need to be re-run.

### 24/01/2020
Begin work on implementing the seqclean function.

### 23/01/2020
Entries now being produced for v3 script.

Place holder terms for testing have been changed to widely useful terms.

Added FTP argument for full FTP address input.

Added function Doc Strings.

Added globally controlled logging statements to minimise duplicate script.

Added argument dest.

Added placeholder for Seqclean.

Added cleaning function.

Added comment to explain regex use.

Addition of Logging statements for debugging rather than innumerable print functions.

Expanded on os.popen blocks - gunzip - mv and rm.

### 22/01/2020
Changing save structure to align with house style.

More use of regex to accomplish individualised file structure for each organism.

Start on cleandatav3.py - recycling much of v2.

Implemented the logging module for easier debugging management.

### 21/01/2020
Removed various errors in structure (too many spaces and gaps.

Changed Quotes so that doubles are used for doc_strings rather than singles.

Fixed an error with regex where too many MissingInfo's were being assigned.

Fixed an error where the final file produced by the entryfunction does not include any massaged headers.

Fixed an error where regex was assigning None to a new_name where length was 2 characters or less.

Fixed regex issue where the gene ens_code would be terminated too early in some cases.

Removal of redundant code.

### 17/01/2020
Removed excessive use of the "\n" character to match "house style".

{header}\n\n{sequence} rather than {header}\n{sequence}.

File save formatting fixed (too many .).

{name}.all.MOD.fa rather than {name}..all.MOD.fa

File save formatting fixed (too few .).

{name}.MOD.fa rather than {name}MOD.fa

Entryper fix )to stop multi all files.

cdna has been changed to an entryper of 5000.

Changed executable settings for cleandatav2.py.

#### Update 2
Bug where script needs to be run 4 times to complete task.

### 16/01/2020
Test runs were failing due to a missing function call in a next of if branches.

Added the missing new_name = massage(name, data_type).

Series of Syntax and grammar changes to improve functionality.

Added a third missing gene symbol catch as a just in case (possibility was caught in the failing tests).

### 15/01/2020
Fixed the improper use of seqclean in entry function.

Added debug feature.

Changed up the ./cleandata.py -h.

Fixed more spelling, grammar and syntax errors.

Addition of numerous print() functions to aid debugging.

Added Folder tree showing the produced file structure.

Changed rm_redundants.

PyCodeStyle Fixes.

PyLint score of 8.83.

DOCS updated.

Re-ordered entry function.

Changed position of rm_redundant function calling.

### 14/01/2020
Fixed the renaming of entries as master file is split.

Script now takes a ftp ensembl link as input as well as the organism name as it would appear on the website e.g. genus_species.

Uses Regex to pull out a organism name.

Fixed spelling and syntax errors.

Fixed Regex errors.

Majority PyCodeStyle compliant.

PyLint 8.12 - Due to unfinished nature of script.

Files are now saved in the format orgname-type-genecounterMOD.fa.

DOCS Updated.

Reordered script to help it make more sense.

Updates to README in the form of Usage instructions and to do list.


### 10/01/2020
Changed README so that the newest change is at the top.

seqclean - rewritten thanks to a better understanding of the original seqclean script - not finished.

Decompress has stopped working - in process of rewriting.

Considering rewriting downandsave to accept ftp address.

Entries needs a rewrite so that the file outputs are saved in a 'type'.all.fa

Possibly change save file generation to reduce the number of nested folders.

#### Update 2
Added decompress to main()

Changed args for easier use in command

t = -TYPE

s = -SAVE

o = -ORGNAME

p = --prefix

c = --clean

Changed the entry function type checking method so it is more comprehensive although more complex.

Simplified decompress - unnecessary complexity.

#### Update 3
Fixed decompress issue.

Massaging step is now finding missing gene_symbols.

### 20/12/19
Fixed the entry functions issue with numbers of entries per file - indentation error.

Completed massage() but there is an error where it will break a dozen files in.

rm_redundants() has been added to.

seqclean() will take some time to understand as well as understand the resulting files.

Added to command structure.

### 19/12/19
decompress() fixed, used the simpler gunzip method rather than importing modules specifically for the task.

#### Update 2
Expanded the folder directory creator so that it doesn't throw a false error if the folder already exists.

Changed argument layouts for consistency.

Changed entryfunction to use option.prefix as an optional argument to specify the name of the produced entry files.

#### Update 3
entryfunction() now working properly.

Indentation Errors.

Expanded to include massage function.

Currently not working.

File locating Error.

Addition of function docs.

Made a start on massage().

Made a start on rm_redundants().

Made changes to account for the fact that ncrna files do not contain .all.fa.gz and instead are .ncrna.fa.gz.

NCRNA Will need reworking as data comes from RefSeq not ensembl.

fleshed out more plans for the script.

Attempting regex.

### 18/12/19
Used the entry splitted from previous project (fastaparsing).

Fleshed out most of the functions with a general pseudo-code.

Added the addition of a directory structure to make downstream sorting easier, e.g. logs go to a log folder and .clean files to another etc.

Removed some modules for compatibility with farm5.

Simplified with use of os module.

downandsave() works - downloads all.fa.gz and mv's to a downloaded folder (/'User-defined'/cleaning_data/downloaded/).

decompress() semi-functional - a file is decompressed but unfortunately the output is corrupted.

### 12/12/19
Added basic argparse command structure.

Added functions:

main()

downandsave()

decompress()

read_fasta()

entryfunction()

seqclean()

massage()

rm_redundants()

Each function has basic outline of duties.

### 10/12/19
Started basic outline of script and master doc.

### 11/12/19
Added Sanity checking and python version checks.