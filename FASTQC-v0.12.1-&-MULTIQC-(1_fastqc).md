# Run FastQC/MultiQC
## 1. Navigate to directory
```
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/1_fastqc
```

## 2. Symbolically link raw data to current directory
```
ln -s ../../raw_data/*.fastqc.gz .
```


## 3. Set up FastQC conda environment
```
conda create -n fastqc -c bioconda fastqc
conda activate fastqc
```

## 4. Make nano script to run FastQC
```
nano run_fastqc.qsh
```

```
#!/bin/bash
#SBATCH --job-name=rna_fastqc
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --array=0-90
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

# creating an array variable containing the file names
FILES=($(ls -1 *.fastq.gz))

# get specific file name, assign it to FQ1
        # note that FILES variable is 0-indexed so
        # for convenience, begin the task IDs with 0
FQ=${FILES[$SLURM_ARRAY_TASK_ID]}

# create output file name
OUT=$(echo $FQ | sed 's/.fastq.gz/.fastQC.out/')

# make output directory to hold all fastqc directories
mkdir fastqc_out

#make fastqc output directory for each file
mkdir fastqc_out/$OUT

fastqc \
        -o fastqc_out/$OUT \
        $FQ \
        -t 1 \
	>& fastQC_out.txt
```


## 5. Run FastQC
```
sbatch run_fastqc.qsh
```
* all slurm outputs can be removed after completion

## 6. Run MultiQC


