# Welcome to the Berlin 2018 Trinity Workshop Wiki!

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
|                    | afternoon | [Uploading own data or identifying and downloading SRA studies of interest](Preparing_your_data) [-slides-](docs/FileZilla_instructions-Berlin2018.pdf)|
|                    |           | [Running Trinity on your own data](Run_Trinity_Personal_Data)
|                    |           |                      |
| Wednesday, June 13 | morning   | [Expression quantification](expression_quantification) [-slides-](docs/5_ExpressionQuantification-Berlin2018.pdf)|
|                    |           | [Quality assessment for assembly](assembly_quality_assessment) [-slides-](docs/6_AssemblyQualityAssessment-Berlin2018.pdf)|
|                    | afternoon | [QC samples and replicates](sample_and_replicate_QC) |
|       |           |                                                |
|  Thursday, June 14  | morning   | [Statistical methods for differential expression analysis](diff_expression) [-slides-](docs/7_DifferentialExpression-Berlin2018.pdf) [-extra slides (Charlotte Soneson)-](http://52.18.118.183:3000/materials/EBI2018/differential_expression.pdf)|
|                    | afternoon | [Transcript clustering and expression profiling](expression_profiling) |
|   |   | [Methods for functional annotation](functional_annotation) [-slides-](docs/8_FunctionalAnnotation-Berlin2018.pdf) |
|                    |  | [Trinotate and TrinotateWeb](trinotate) |
|                    |   7pm         |  Dinner @ [Golgatha, Katzbachstraße, Berlin](https://www.google.com/maps/place/Golgatha/@52.4867036,13.3763856,17z/data=!3m1!4b1!4m5!3m4!1s0x47a850247c29c633:0x1c09cb14d10762b7!8m2!3d52.4867004!4d13.3785796) |
|                    |           |                 |
|   Friday, June 15  | morning | Special Topics: Gene Set Enrichment Analysis and Inference in Biological Networks [-GSEA slides-](docs/9_Nicolas-Delhomme_Gene-Set-Enrichment-Analysis_Berlin2018.pdf) [-Network slides-](docs/10_Bastian-Schiffthaler_Networks_Berlin2018.pdf)|
|   |   | Independent work on personal project data |
|                    |  afternoon         | Continued independent work on personal project data |
|                    |                    | [Participant presentations](participant_presentations)  | 
|                    |                    | [Downloading your data from the workshop cloud server](download_workshop_data) |   
|                    |                    | [Running the Workshop Software via Docker Locally](run_workshop_docker_locally)|
         

# Suggested readings and resources:

*  Trinity protocol paper: <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3875132/>
*  Trinity website and documentation: <https://github.com/trinityrnaseq/trinityrnaseq/wiki>
*  Comparing differential expression methods: <https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-14-91>
*  Transcript vs. gene level expression DE: <https://www.ncbi.nlm.nih.gov/pubmed/26925227>
*  Number of sample replicates needed for DE studies: <https://www.ncbi.nlm.nih.gov/pubmed/27022035>
*  Specialty topic: Robust gene network inference: <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3512113/>
*  Advanced RNA-Seq Data Analysis Course (EBI, Cambridge UK, 2018): <http://52.18.118.183:3000/>

# Misc notes

For those with mixed samples, please explore methods for [selecting or depleting sequences based on target alignments](Selective-sequence-subtraction-using-bowtie2-in-prep-for-Trinity-assembly)


## Windows-users: 

"Get that linux feeling ... on windows"
  cygwin: <https://www.cygwin.com/>
