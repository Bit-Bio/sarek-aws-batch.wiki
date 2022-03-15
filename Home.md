# Welcome to the sarek-aws-batch wiki!

## Intro

Start of the Wiki 

## Running via Nextflow 

```
nextflow run Bit-Bio/sarek-aws-batch \
  -r <repo branch> \
  -c <run.config> \
  --tools FreeBayes \
  --input 's3://<>' \
  --outdir 's3://<>' \
  --known_indels '<>'\
  --known_indels_index '<>' \
  --bwa "s3://ngi-igenomes/igenomes/Homo_sapiens/GATK/GRCh38/Sequence/BWAIndex/Homo_sapiens_assembly38.fasta.64" \
  --no_intervals \
  --igenomes_base 's3://ngi-igenomes/igenomes'
```

### Inputs explained

`nextflow run Bit-Bio/sarek-aws-batch`


## Running via AWS CLI
 