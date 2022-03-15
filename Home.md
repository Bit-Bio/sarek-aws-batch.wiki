# Welcome to the sarek-aws-batch wiki!

## Intro

Start of the Wiki 

## Running via Nextflow 

```
nextflow run Bit-Bio/sarek-aws-batch \
  -r bug-bwa-index \
  -c /Users/panix/Dev_work/BitBio/run_scripts_aws/sarek/aws-sarek-bitbio.config \
  --tools FreeBayes \
  --input 's3://bitbio.nextflow/Jambler/testing/iPEACE_S1_samplesheet.tsv' \
  --outdir 's3://bitbio.nextflow/Jambler/testing/test4/' \
  --known_indels 'https://raw.githubusercontent.com/nf-core/test-datasets/sarek/reference/Mills_1000G_gold_standard_and_1000G_phase1.indels.b37.small.vcf.gz'\
  --known_indels_index 'https://raw.githubusercontent.com/nf-core/test-datasets/sarek/reference/Mills_1000G_gold_standard_and_1000G_phase1.indels.b37.small.vcf.gz' \
  --bwa "s3://ngi-igenomes/igenomes/Homo_sapiens/GATK/GRCh38/Sequence/BWAIndex/Homo_sapiens_assembly38.fasta.64" \
  --no_intervals \
  --igenomes_base 's3://ngi-igenomes/igenomes'
```

### Inputs explained

`nextflow run Bit-Bio/sarek-aws-batch`


## Running via AWS CLI
 