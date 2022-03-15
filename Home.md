# Welcome to the sarek-aws-batch wiki!

## Intro

Start of the Wiki 

## Running via Nextflow 

### Quickstart 

This is the target minimal run info needed 
```
nextflow run Bit-Bio/sarek-aws-batch \
  -c <run.config> \
  --tools FreeBayes \
  --input 's3://<>' \
  --outdir 's3://<>' \
```


This is the current info required due to issues with the Sarek pipeline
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

**Essential**
* `nextflow run Bit-Bio/sarek-aws-batch` - This is the main run command that tells Nextflow to use the GitHub repo Bit-Bio/sarek-aws-batch
*  `-c` - This is the path to the Nextflow config file for the pipeline. You can use the shared config on s3 or a local copy
* `--tools` - This specifies the tools to use in the pipeline. Options include:
  * Freebayes
  * etc... 
* `--input` - This is your input TSV file, link to formatting to be added here. This can a s3 path.
* `--outdir` - This is where the results will be placed. This can a s3 path.
* `--known_indels` - Path to a known indels VCF file (To be moved to optional)
* `--known_indels_index` - Path to a known indels VCF file index (To be moved to optional)
* `--bwa` - Path to BWA index for the genome fasta file. Provide the path to the file without the extension (bwt, ann, etc). (To be made redundant)
* `--no_intervals` - Currently needed to avoid errors


**Optional**
* `-r` - This flag specifies which branch of the repository to use
* `--igenomes_base` - Path to reference genomes, by default is `s3://ngi-igenomes/igenomes` 



## Running via AWS CLI



## FAQ

* What is an s3 path? 
* Where is the work directory?
* How do I specify another reference? 
* How do I store my AWS credentials using direnv? 
> Putting this here for now: https://direnv.net
* How do I set up Nextflow to have access to private repositories? 
> Putting this here for now: https://www.nextflow.io/blog/2021/configure-git-repositories-with-nextflow.html

 