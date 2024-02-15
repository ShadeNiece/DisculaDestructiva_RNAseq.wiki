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
conda activate fast
```

## 4. Run fastp
```
#!/bin/bash
#SBATCH --job-name=fastp_array
#SBATCH --nodes=1
#SBATCH --ntasks=20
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

# create an array variable containing the file names
FILES=($(ls -1 *R1*.fastq.gz))

# get specific file name, assign it to the array function
        # note that FILE variable is 0-indexed so
        # for convenience we also began the task IDs with 0
FQ=${FILES[$SLURM_ARRAY_TASK_ID]}

# create an output file name
OUT=$(echo $FQ | sed 's/.fastq.gz//')

# define read 1 and read 2 from the array
r1=${FQ}
r2=`sed 's/R1_001.fastq.gz/R2_001.fastq.gz/' <(echo ${FQ})`

echo "Read 1: $r1"
echo "Read 2: $r2"

fastp -i ${r1} -o fastp_out/${r1_out} \
         -I ${r2} -o fastp_out/${r2_out} \
        --adapter_fasta universal_adapters.fasta \
        --average_qual 30 \
        --detect_adapter_for_pe \
        --qualified_quality_phred 30 \
        --cut_front \
        --cut_tail \
        --cut_window_size 4 \
        --length_required 50 \
        --thread 20 \
        --html fastp_out/${OUT}.html \
        --unpaired1 fastp_out/unpaired/${OUT}_unpaired \
        --unpaired2 fastp_out/unpaired/${OUT}_unpaired
```