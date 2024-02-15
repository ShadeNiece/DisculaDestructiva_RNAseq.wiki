# Run FastQC/MultiQC
## 1. Navigate to directory
```
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/1_fastqc
```

## 2. Make nano script to run FastQC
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
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

module load fastqc

for file in ../../raw_data/*.fastq.gz
do
  	base=$(basename "$file" | sed 's/.fastq.gz//')
        echo "$base"
        fastqc -o fastqc_output --threads 30 $file
done
```

Before running FastQC, make the `fastqc_output` directory
```
mkdir fastqc_output
```

## 3. Run FastQC
```
sbatch run_fastqc.qsh
```


