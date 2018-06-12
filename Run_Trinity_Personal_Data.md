
# Running Trinity on your own data:

First, create a file 'samples.txt' with the following format:

condition(tab)replicate(tab)left.fq(tab)right.fq(tab)
...

For example, if I had just 2 conditions with each having 2 bio replicates, my samples.txt file might look like so:

```
condA    condA_rep1    condA_rep1_1.fastq.gz     condA_rep1_2.fastq.gz
condA    condA_rep2    condA_rep2_1.fastq.gz     condA_rep2_2.fastq.gz
condB    condB_rep1    condB_rep1_1.fastq.gz     condB_rep1_2.fastq.gz
condB    condB_rep2    condB_rep2_1.fastq.gz     condB_rep2_2.fastq.gz
```

Once you have your samples.txt file, you can then run Trinity like so:

    $TRINITY_HOME/Trinity --samples_file  samples_file.txt \
        --CPU 6 --max_memory 10G --seqType fq --output my_trinity_outdir

>If based on your fastqc results, it's clear that you will benefit from quality trimming, feel free to include the parameter '--trimmomatic'


