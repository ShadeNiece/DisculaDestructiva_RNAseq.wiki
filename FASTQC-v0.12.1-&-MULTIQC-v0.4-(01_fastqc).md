# Run FastQC/MultiQC
## 1. Navigate to directory
```
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/01_fastqc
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
I have 144 files, and ISAAC has max task arrays set to 90, so I will need to run two sets of this script: one for 0-90 and one for 91-144
```
#!/bin/bash
#SBATCH --job-name=rna_fastqc
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --mem=5G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --array=0-90
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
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

mkdir fastqc_out
mkdir fastqc_out/$OUT

fastqc \
        -o fastqc_out/$OUT \
        $FQ \
        -t 1
```

## 5. Run FastQC
```
sbatch run_fastqc.qsh
```
* all slurm outputs can be removed after completion

## 6. Run FastQC again with other arrays 91-144
```
#!/bin/bash
#SBATCH --job-name=rna_fastqc
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --mem=5G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --array=91-144
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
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

mkdir fastqc_out
mkdir fastqc_out/$OUT

fastqc \
        -o fastqc_out/$OUT \
        $FQ \
        -t 1
```
* There was one file that was empty because I specified one too many arrays, but I made sure I had all 144 files by going into the `fastqc_out` directory and doing `ls | wc -l` to count the number of subsequent directories, which was 144 so we're good.

## 7. Run MultiQC
```
# I made sure I'm back in my main `01_fastqc` directory
conda install  -c bioconda multiqc
multiqc .
```
* This will produce a directory named `multiqc_report_data` and an html file named `multiqc_report.html` that I'm going to copy over to my desktop and look at

## 8. Copy MultiQC output to desktop
```
# In personal computer terminal:
scp 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/01_fastqc/multiqc_report.html' .
open multiqc_report.html
```
Here are some of the plots:
![fastqc_sequence_quality_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/d5c63621-ebe6-41b0-bf91-604aca8db15d)

![fastqc_per_seq_quality_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/8560cc11-89cb-4eb1-ab50-146889503a45)

![fastqc_adapter_content_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/0576a8a4-5916-4ca8-a762-ff2a43c436fc)

![fastqc_seq_dup_levels_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/2acf40ec-9747-43f2-a117-df8d444de8eb)



