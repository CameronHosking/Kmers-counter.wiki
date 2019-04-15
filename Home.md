# Welcome to the Kmers-counter wiki!
# Arguments
Arguments are supplied as either flags or key value pairs separated with an equals sign.

## Required arguments

**input=\<filename\>** 
This specifies the input file which must be in fasta format or just a string of characters

**K=\<integer\>** 
This specifies the length of kmers to count, currently supports values between 1 and 15 inclusive


## Optional arguments

**outputZeros** 
If this flag is present than kmers with counts of zero are output otherwise they are skipped

**split** 
If this flag is present then kmer counts between id tags (which are defined as lines starting with '>') are counted separately and output into separate files. Each file is headed by the id tag.