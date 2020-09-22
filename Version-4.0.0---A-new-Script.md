During lockdown, I decided that this script needed rewriting. I feel as though as my skills have advanced via my apprenticeship this should be reflected in my work.

In light of this I have rewritten this script, all of the basic functions still exist but unnecessary ones such as generating an url when given an organism name have been removed. This also locked the script to a specific version of ensembl which is not ideal.

Among these changes include:

- FTPLib and time where replaces as the same job could be performed by subprocess.Popen() and subprocess.Popen().wait() which waits for a job to finish before carrying on.

- Main function was dramatically simplified.

- Addition of being able to download and parse NCBI FTPs.