# Running Trinity using your own data

To ensure that we have sufficient computational resources and time available to generate an assembly that will be useful for training in this workshop, let's limit the number of reads that we assemble to 100k total reads per biological replicate.  

If you have many replicates and would end up accumulating more than 5M PE reads, then let's divide the 10M reads among all replicates so the total number of reads to assemble will be not greater than 5M.

##  How to extract a subset of reads

If starting from gzipped fastq files, we would want to run the following per sample, extracting the top (100k * 4) or (n * 4) number of lines, where n is the number of reads we would want to extract from the fastq file, with 4 lines per fastq sequence record. An example command is as follows:

    %  zcat file.fastq.gz | head -n 400000  | gzip > file.100k.gz

