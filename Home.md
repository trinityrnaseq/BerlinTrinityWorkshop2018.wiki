# Welcome to the Berlin 2018 Trinity Workshop Wiki!

[Introductory slides from Carlo Pecoraro](docs/Physalia_courses_TrinityWS2017.pdf)

[Student AWS Instances Table](student_AWS_instances_table)

# Agenda

| Day                | Time      | Activities |
| ------------------ | --------- | ---------- |
| Monday, June 11    | morning   | Workshop Introduction [-slides-](docs/1_IntroToTrinityRNASeq-Berlin2018.pdf)|
|                    |           | Exploring the Computational Infrastructure [-slides-](docs/2_ExploreComputationalInfrastructure-Berlin2018.pdf)|
|                    | afternoon | [Unix command-line review](unix_intro_tutorial)|
|                    |           | [Data overview and setup](data_overview_and_setup)
|                    |           | [Using FASTQC and Trimmomatic](fastqc_trimmomatic_normalization) [-slides-](docs/3_Fastqc_and_trimmomatic-Berlin2018.pdf)|
|                    |           |                              |
| Tuesday, June 12   | morning   | [Trinity de novo transcriptome assembly](trinity_assembly) [-slides-](docs/4_TrinityAssembly-Berlin2018.pdf)|
|                    | afternoon | Uploading own data or identifying and downloading SRA studies of interest [-slides-](docs/FileZilla_instructions-Berlin2018.pdf)|
|                    |           |                      |
| Wednesday, June 13 | morning   | [Expression quantification](expression_quantification) [-slides-](docs/5_ExpressionQuantification-Berlin2018.pdf)|
|                    |           | [Quality assessment for assembly](assembly_quality_assessment) [-slides-](docs/6_AssemblyQualityAssessment-Berlin2018.pdf)|
|                    | afternoon | [QC samples and replicates](sample_and_replicate_QC) |
|       |           |                                                |
|  Thursday, June 14  | morning   | [Statistical methods for differential expression analysis](diff_expression) [-slides-](docs/7_DifferentialExpression-Berlin2018.pdf)|
|                    | afternoon | [Transcript clustering and expression profiling](expression_profiling) |
|   |   | [Methods for functional annotation](functional_annotation) [-slides-](docs/8_FunctionalAnnotation-Berlin2018.pdf) |
|                    |  | [Trinotate and TrinotateWeb](trinotate) |
|                    |           |                 |
|   Friday, June 15  | morning | [Functional enrichment analysis](functional_enrichment) |
|   |   | Review and custom data analyses |
|                    |           | [Comments on software installations for later use on different resources](installation_notes) |

# Suggested readings and resources:

*  Trinity protocol paper: <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3875132/>
*  Trinity website and documentation: <https://github.com/trinityrnaseq/trinityrnaseq/wiki>
*  Comparing differential expression methods: <https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-14-91>
*  Transcript vs. gene level expression DE: <https://www.ncbi.nlm.nih.gov/pubmed/26925227>
*  Number of sample replicates needed for DE studies: <https://www.ncbi.nlm.nih.gov/pubmed/27022035>
*  Specialty topic: Robust gene network inference: <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3512113/>

# Misc notes

## Downloading files from SRA:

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


## Windows-users: 

"Get that linux feeling ... on windows"
  cygwin: <https://www.cygwin.com/>


