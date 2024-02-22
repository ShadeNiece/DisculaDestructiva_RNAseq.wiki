# Run fastp
## 1. Navigate to directory
```
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis
mkdir 02_fastp
cd 02_fastp
```

## 2. Link files 
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/raw_data/*.fastq.gz .
```

## 3. Set up fast conda environment
```
conda create -n fastp -c bioconda fastp
conda activate fastp
```

## 4. Symbolically link Illumina adaptors fasta file
```
ln -s ../../../universal_adaptors.fasta .
```

## 5. Run fastp
The following is for task array 0-90. Another one will need to be ran for 91-144 after it finishes since Isaac only does 90 task arrays at one time.
```
#!/bin/bash
#SBATCH --job-name=fastp_array
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=15G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --array=0-90
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "host name : " `hostname`
echo This is array task number $SLURM_ARRAY_TASK_ID

# Activate conda environment
eval "$(conda shell.bash hook)"
conda activate fastp

# create an array variable containing the file names
FILES=($(ls -1 *R1*.fastq.gz))

# get specific file name, assign it to the array function
        # note that FILE variable is 0-indexed so
        # for convenience we also began the task IDs with 0
FQ=${FILES[$SLURM_ARRAY_TASK_ID]}

# create an output file name
OUT=$(echo $FQ | sed 's/.fastq.gz//')

#Make outdirectories
mkdir fastp_out
mkdir fastp_out/unpaired

# define read 1 and read 2 from the array
r1=${FQ}
r2=`sed 's/R1_001.fastq.gz/R2_001.fastq.gz/' <(echo ${FQ})`

r1_out=$(basename $r1 | sed 's/_001.fastq.gz/_trimmed.fastq.gz/')
r2_out=$(basename $r2 | sed 's/_001.fastq.gz/_trimmed.fastq.gz/')

echo "Read 1: $r1"
echo "Read 2: $r2"

fastp \
        -i ${r1} \
        -o fastp_out/${r1_out} \
        -I ${r2} \
        -O fastp_out/${r2_out} \
        --adapter_fasta universal_adapters.fasta \
        --detect_adapter_for_pe \
        --length_required 30 \
        --disable_quality_filtering \
        --thread 10 \
        --html fastp_out/${OUT}.html \
        --unpaired1 fastp_out/unpaired/${OUT}_unpaired \
        --unpaired2 fastp_out/unpaired/${OUT}_unpaired
```
* In an effort to reduce bias introduction to my future DGE analysis, I don't want to implement too stringent filtering. Thus, I only filtered for adaptor contamination as well as a base read length of at least 30bp. Reads that are too short to be uniquely placed will be multi mapped and filtered later, so it's better to have less stringent filtering here.
* `-Q`: disable quality filtering (quality filtering is enabled by default (Q score of 15), so I'm disabling any quality filtering whatsoever.
I forgot that fastp runs in pairs, so I didn't actually need 144 iterations, I just had 72

Now I can run multiQC
```
conda activate fastqc
multiqc .
```

I left out the json part out of my script that was supposed to create a json file for every sample, so I'm just re-running fastqc in the `fastp_out` directory and then running multiqc.
```
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/02_fastp/fastp_out
```
```
nano run_fastqc.qsh

#!/bin/bash
#SBATCH --job-name=rna_fastqc
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --mem=5G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --array=0-71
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

Run multiqc after fastqc finishes
```
multiqc .
```

After looking at the trimmed multiqc report, there were still poly-A and poly-G adaptors present. These can both be set as flags in fastp, so I'm going re-run fastp with those flags and also go ahead and fix my previous json file issue mentioned above. 

## 6. Re-run fastp
```
#!/bin/bash
#SBATCH --job-name=fastp_array
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=15G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --array=0-71
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
#SBATCH --time=3:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "host name : " `hostname`
echo This is array task number $SLURM_ARRAY_TASK_ID

# Activate conda environment
eval "$(conda shell.bash hook)"
conda activate fastp

# create an array variable containing the file names
FILES=($(ls -1 *R1*.fastq.gz))

# get specific file name, assign it to the array function
        # note that FILE variable is 0-indexed so
        # for convenience we also began the task IDs with 0
FQ=${FILES[$SLURM_ARRAY_TASK_ID]}

# create an output file name
OUT=$(echo $FQ | sed 's/.fastq.gz//')

#Make outdirectories
mkdir fastp_out
mkdir fastp_out/unpaired

# define read 1 and read 2 from the array
r1=${FQ}
r2=`sed 's/R1_001.fastq.gz/R2_001.fastq.gz/' <(echo ${FQ})`

r1_out=$(basename $r1 | sed 's/_001.fastq.gz/_trimmed.fastq.gz/')
r2_out=$(basename $r2 | sed 's/_001.fastq.gz/_trimmed.fastq.gz/')

echo "Read 1: $r1"
echo "Read 2: $r2"

fastp \
        -i ${r1} \
        -o fastp_out/${r1_out} \
        -I ${r2} \
        -O fastp_out/${r2_out} \
        --adapter_fasta universal_adapters.fasta \
        --detect_adapter_for_pe \
        --length_required 30 \
        --disable_quality_filtering \
        --trim_poly_g \
        --trim_poly_x \
        --thread 10 \
        --json fastp_out/${OUT}.json \
        --html fastp_out/${OUT}.html \
        --unpaired1 fastp_out/unpaired/${OUT}_unpaired \
        --unpaired2 fastp_out/unpaired/${OUT}_unpaired
```
After re-running fastp, I then re-ran fastqc and multiqc
```
conda activate fastqc
sbatch run_fastqc.qsh
multiqc .
```

After copying to my desktop and looking at the multiqc output, there ended up being even more adaptors present after trimming with the additional poly-G and poly-A filters..not sure exactly why. I think testing other trimmers would be beneficial to compare if this is just a fastp issue or consistent across different trimmers. I will be testing Skewer now.
