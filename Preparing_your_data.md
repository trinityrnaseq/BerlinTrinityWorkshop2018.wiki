# Running Trinity using your own data

To ensure that we have sufficient computational resources and time available to generate an assembly that will be useful for training in this workshop, let's limit the number of reads that we assemble to 100k total reads per biological replicate.  

If you have many replicates and would end up accumulating more than 5M PE reads, then let's divide the 10M reads among all replicates so the total number of reads to assemble will be not greater than 5M.

##  How to extract a subset of reads

If starting from gzipped fastq files, we would want to run the following per sample, extracting the top (100k * 4) or (n * 4) number of lines, where n is the number of reads we would want to extract from the fastq file, with 4 lines per fastq sequence record. An example command is as follows:

    %  zcat file.fastq.gz | head -n 400000  | gzip > file.100k.gz


# Alternatively, Downloading RNA-Seq data of interest from SRA:

The command below will generate an 'interleaved' fastq file, where record 1 is followed immediately by record 2, and we'll extract the top 1M read pairs (which = 8M top lines due to the interleaving).

>below, we retrieve SRA accession: SRR390728 and use the -X 5 parameter to simply limit the number of reads in this small example.  When you run it with your sample of interest, use your SRR-value and do not use the -X 5 parameter.

    % fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files -X 5 -Z  SRR390728 | \
           head -n8000000 | gzip > SRR390728.interleaved.fastq.gz

Now, to de-interleave and generate the two separate fastq files for the 'left' and 'right' read mates, we can do the following:

    % gunzip -c SRR390728.interleaved.fastq.gz | \
      paste - - - - - - - - | \
      tee >(cut -f 1-4 | tr '\t' '\n' | gzip > SRR390728_1.fastq.gz) | \
      cut -f 5-8 | tr '\t' '\n' | gzip -c > SRR390728_2.fastq.gz

>above is adapted from: https://biowize.wordpress.com/2015/03/26/the-fastest-darn-fastq-decoupling-procedure-i-ever-done-seen/


## Just for fun, here's an example where the entire process is piped together (most complicated command I've every written in linux)

    % fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files -X 5 -Z  SRR390728 | \
      paste - - - - - - - - | \
      head -n1000000 | \
      tee >(cut -f 1-4 | tr '\t' '\n' | gzip > reads-1.fastq.gz) | \
      cut -f 5-8 | tr '\t' '\n' | gzip -c > reads-2.fastq.gz

