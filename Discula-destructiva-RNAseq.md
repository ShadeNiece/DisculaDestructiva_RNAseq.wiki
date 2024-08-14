## Background
* Genome Assembly GitHub: [https://github.com/ShadeNiece/DisculaDestructiva_GenomeAssembly-Annotation/wiki/Discula-destructiva-HiFi-Assembly-%5BUPDATED%5D](https://github.com/ShadeNiece/DisculaDestructiva_GenomeAssembly-Annotation/wiki/Discula-destructiva-HiFi-Assembly-%5BUPDATED%5D)
* Genome Annotation GitHub: [https://github.com/ShadeNiece/DisculaDestructiva_GenomeAssembly-Annotation/wiki/Discula-destructiva-Genome-Annotation](https://github.com/ShadeNiece/DisculaDestructiva_GenomeAssembly-Annotation/wiki/Discula-destructiva-Genome-Annotation)
* Locations of stored raw RNAseq data:

> * ISAAC-NG directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/raw_data`
> * Google Drive Backup: [lwy647@vols.utk.edu](mailto:lwy647@vols.utk.edu) `My Drive/Shade Niece_Grad School/MS_Discula_Destructiva_Project/Bioinformatics Data Analyses/Discula_raw_data/Discula_raw/RNAseq`
> * Sarah's external hard drive


***

## Pipeline
<details><summary> 01. Read Processing </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/01_read_renaming`
* All of my raw RNAseq reads came in separated between different runs and their respective treatments between each isolate. I have concatenated all the respective files together below for subsequent analysis.

1. Symlink all the files to the current directory
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/raw_data/*.fastq.gz .
```

2. Cat all the reads together in their respective groups
```
cat WAP31_3PDA*R1_001.fastq.gz > WAP31_3PDA_combined_R1.fastq.gz
cat WAP31_3PDA*R2_001.fastq.gz > WAP31_3PDA_combined_R2.fastq.gz
cat WAP31_3Oak*R1_001.fastq.gz > WAP31_3OAK_combined_R1.fastq.gz
cat WAP31_3Oak*R2_001.fastq.gz > WAP31_3OAK_combined_R2.fastq.gz
cat WAP31_2PDA*R1_001.fastq.gz > WAP31_2PDA_combined_R1.fastq.gz
cat WAP31_2PDA*R2_001.fastq.gz > WAP31_2PDA_combined_R2.fastq.gz
cat WAP31_2Oak*R1_001.fastq.gz > WAP31_2OAK_combined_R1.fastq.gz
cat WAP31_2Oak*R2_001.fastq.gz > WAP31_2OAK_combined_R2.fastq.gz
cat WAP31_1PDA*R1_001.fastq.gz > WAP31_1PDA_combined_R1.fastq.gz
cat WAP31_1PDA*R2_001.fastq.gz > WAP31_1PDA_combined_R2.fastq.gz
cat WAP31_1Oak*R1_001.fastq.gz > WAP31_1OAK_combined_R1.fastq.gz
cat WAP31_1Oak*R2_001.fastq.gz > WAP31_1OAK_combined_R2.fastq.gz
```
```
cat VA17B_3PDA*R1_001.fastq.gz > VA17B_3PDA_combined_R1.fastq.gz
cat VA17B_3PDA*R2_001.fastq.gz > VA17B_3PDA_combined_R2.fastq.gz
cat VA17B_3Oak*R1_001.fastq.gz > VA17B_3OAK_combined_R1.fastq.gz
cat VA17B_3Oak*R2_001.fastq.gz > VA17B_3OAK_combined_R2.fastq.gz
cat VA17B_2PDA*R1_001.fastq.gz > VA17B_2PDA_combined_R1.fastq.gz
cat VA17B_2PDA*R2_001.fastq.gz > VA17B_2PDA_combined_R2.fastq.gz
cat VA17B_2Oak*R1_001.fastq.gz > VA17B_2OAK_combined_R1.fastq.gz
cat VA17B_2Oak*R2_001.fastq.gz > VA17B_2OAK_combined_R2.fastq.gz
cat VA17B_1PDA*R1_001.fastq.gz > VA17B_1PDA_combined_R1.fastq.gz
cat VA17B_1PDA*R2_001.fastq.gz > VA17B_1PDA_combined_R2.fastq.gz
cat VA17B_1Oak*R1_001.fastq.gz > VA17B_1OAK_combined_R1.fastq.gz
cat VA17B_1Oak*R2_001.fastq.gz > VA17B_1OAK_combined_R2.fastq.gz
```
```
cat ASIII_2_3PDA*R1_001.fastq.gz > AS111_3PDA_combined_R1.fastq.gz
cat ASIII_2_3PDA*R2_001.fastq.gz > AS111_3PDA_combined_R2.fastq.gz
cat ASIII_2_3Oak*R1_001.fastq.gz > AS111_3OAK_combined_R1.fastq.gz
cat ASIII_2_3Oak*R2_001.fastq.gz > AS111_3OAK_combined_R2.fastq.gz
cat ASIII_2_2PDA*R1_001.fastq.gz > AS111_2PDA_combined_R1.fastq.gz
cat ASIII_2_2PDA*R2_001.fastq.gz > AS111_2PDA_combined_R2.fastq.gz
cat ASIII_2_2Oak*R1_001.fastq.gz > AS111_2OAK_combined_R1.fastq.gz
cat ASIII_2_2Oak*R2_001.fastq.gz > AS111_2OAK_combined_R2.fastq.gz
cat ASIII_2_1PDA*R1_001.fastq.gz > AS111_1PDA_combined_R1.fastq.gz
cat ASIII_2_1PDA*R2_001.fastq.gz > AS111_1PDA_combined_R2.fastq.gz
cat ASIII_2_1Oak*R1_001.fastq.gz > AS111_1OAK_combined_R1.fastq.gz
cat ASIII_2_1Oak*R2_001.fastq.gz > AS111_1OAK_combined_R2.fastq.gz
```

3. Now remove the symlinked files since we don't need those anymore
```
rm *001.fastq.gz
```

</details>
</p>

<details><summary> 02. FastQC (v0.12.1) Pre-Trimming </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/02_fastqc`

1. Symlink raw RNAseq reads for the combined isolates/treatments
```
ln -s ../01_read_renaming/*.fastq.gz .
```

2. Set up FastQC conda environment
```
conda create -n fastqc -c bioconda fastqc
conda activate fastqc
```

3. Run FastQC v0.12.1
```
nano 01_run_fastqc.qsh
```
```
#!/bin/bash
#SBATCH --job-name=rna_fastqc
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=5G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate fastqc

for file  in *.fastq.gz
do
  	BASE=$(basename "$file" | sed 's/.fastq//')
        echo "File $file"
        echo "Base $BASE"
        mkdir $BASE.fastQC

        fastqc -o $BASE.fastQC --threads 20 $file >& $BASE.fastQC.out
done
```
```
sbatch 01_run_fastqc.qsh
```

4. Run MultiQC v1.0.dev0
```
# within the same `02_fastqc` directory:
conda create -n multiqc -c bioconda multiqc
conda activate multiqc
multiqc .
```
* This will produce a directory named `multiqc_data` and an html file named `multiqc_report.html` that I'm going to copy over to my desktop and look at.

![fastqc_per_base_sequence_quality_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/0705b9b3-1d55-4e63-b8e4-057cb77384a3)

![fastqc_per_sequence_gc_content_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/f7b316b0-fc46-4bb5-8a84-b37b35388d43)

<img width="909" alt="Screen Shot 2024-06-16 at 3 26 58 PM" src="https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/8846dd77-b0f6-420a-bcbd-4ac6b21b6849">

</details>
</p>


<details><summary> 03a. Fastp (v0.23.2) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/03a_fastp_trimming`

1. Symlink raw RNAseq reads for the combined isolates/treatments as well as the universal adaptors file
```
ln -s ../01_read_renaming/*.fastq.gz .
ln -s ../../../universal_adapters.fasta .
```

2. Install Fastp
```
conda create -n fastp -c bioconda fastp
```

3. Run Fastp
```
nano 01_run_fastp.qsh
```
```
#!/bin/bash
#SBATCH --job-name=fastp_array
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=25G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --array=0-35
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "host name : " `hostname`
echo This is array task number $SLURM_ARRAY_TASK_ID

# Activate conda environment
eval "$(conda shell.bash hook)"
conda activate fastp

# create an array variable containing the file names
FILES=($(ls -1 *R1.fastq.gz))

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
r2=`sed 's/R1.fastq.gz/R2.fastq.gz/' <(echo ${FQ})`

r1_out=$(basename $r1 | sed 's/.fastq.gz/_trimmed.fastq.gz/')
r2_out=$(basename $r2 | sed 's/.fastq.gz/_trimmed.fastq.gz/')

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
        --cut_front \
        --cut_tail \
        --cut_window_size 4 \
        --trim_poly_g \
        --trim_poly_x \
        --poly_x_min_len 5 \
        --poly_g_min_len 5 \
        --thread 20 \
        --json fastp_out/${OUT}.json \
        --html fastp_out/${OUT}.html \
        --unpaired1 fastp_out/unpaired/${OUT}_unpaired \
        --unpaired2 fastp_out/unpaired/${OUT}_unpaired
```
```
sbatch 01_run_fastp.qsh
```

</details>
</p>


<details><summary> 03b. bbduk (v39.06) Trimming </summary>
<p>

Fastp wasn't removing all of the poly-A and poly-G adaptor contamination. I read some people recommend bbduk, which is part of the bbmap program. I already have bbmap conda installed so let's try that.

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/03b_bbduk_trimming`

Documentation: [https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbduk-guide/](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbduk-guide/) & [https://github.com/BioInfoTools/BBMap/blob/master/sh/bbduk.sh](https://github.com/BioInfoTools/BBMap/blob/master/sh/bbduk.sh)

1. Symlink the trimmed RNAseq reads from fastp that still have poly-A and poly-G contamination as well as the adaptor file
```
ln -s ../../../universal_adapters.fasta .
ln -s ../03_fastp/fastp_out/*trimmed.fastq.gz .
```

2. Run bbduk
```
nano 01_run_bbduk.qsh
```
```
#!/bin/bash
#SBATCH --job-name=bbduk_array
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=25G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --array=0-35
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "host name : " `hostname`
echo This is array task number $SLURM_ARRAY_TASK_ID

# Activate conda environment
eval "$(conda shell.bash hook)"
conda activate bbmap

# create an array variable containing the file names
FILES=($(ls -1 *R1_trimmed.fastq.gz))

# get specific file name, assign it to the array function
        # note that FILE variable is 0-indexed so
        # for convenience we also began the task IDs with 0
FQ=${FILES[$SLURM_ARRAY_TASK_ID]}

# create an output file name
OUT=$(echo $FQ | sed 's/.fastq.gz//')

#Make outdirectories
mkdir bbduk_out

# define read 1 and read 2 from the array
r1=${FQ}
r2=`sed 's/R1_trimmed.fastq.gz/R2_trimmed.fastq.gz/' <(echo ${FQ})`

r1_out=$(basename $r1 | sed 's/trimmed.fastq.gz/retrimmed.fastq.gz/')
r2_out=$(basename $r2 | sed 's/trimmed.fastq.gz/retrimmed.fastq.gz/')

echo "Read 1: $r1"
echo "Read 2: $r2"

/nfs/home/lwy647/software/bbmap/bbduk.sh \
        threads=20 \
        in1=${r1} \
        out1=bbduk_out/${r1_out} \
        in2=${r2} \
        out2=bbduk_out/${r2_out} \
        ref=universal_adapters.fasta \
        trimpolya=10 \
        trimpolyg=10
```
```
sbatch 01_run_bbduk.qsh
```

Re-trimmed reads: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/03b_bbduk_trimming/bbduk_out/*retrimmed.fastq.gz`

</details>
</p>


<details><summary> 04. FastQC (v0.12.1) Post-Trimming on Fastp-trimmed Reads </summary>
<p>

Directory for fastp trimmed reads: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/04_fastqc_post-trimming/fastp_trimmed_reads`

1. Link trimmed reads
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/03_fastp/fastp_out/*trimmed.fastq.gz .
```

2. Run FastQC v0.12.1
```
nano 01_run_fastqc.qsh
```
```
#!/bin/bash
#SBATCH --job-name=rna_fastqc
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=5G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --array=0-35
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate fastqc

# create an array variable containing the file names
FILES=($(ls -1 *.fastq.gz))

# get specific file name, assign it to the array function
        # note that FILE variable is 0-indexed so
        # for convenience we also began the task IDs with 0
file=${FILES[$SLURM_ARRAY_TASK_ID]}

BASE=$(basename "$file" | sed 's/.fastq.gz//')
echo "File $file"
echo "Base $BASE"
mkdir $BASE.fastQC

fastqc -o $BASE.fastQC --threads 20 $file >& $BASE.fastQC.out
```
```
sbatch 01_run_fastqc.qsh
```

3. Run MultiQC (v1.0.dev0)
```
conda activate multiqc
multiqc .
```

4. Remove the `.err` & `.out` array files since they're not needed.

</details>
</p>


<details><summary> 04. FastQC (v0.12.1) Post-Trimming on bbduk-trimmed Reads </summary>
<p>

Directory for bbduk-trimmed reads: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/04_fastqc_post-trimming/bbduk_trimmed_reads`

1. Link trimmed reads
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/03b_bbduk_trimming/bbduk_out/*retrimmed.fastq.gz .
```

2. Run FastQC v0.12.1
```
nano 01_run_fastqc.qsh
```
```
#!/bin/bash
#SBATCH --job-name=rna_fastqc
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=5G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --array=0-35
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate fastqc

# create an array variable containing the file names
FILES=($(ls -1 *.fastq.gz))

# get specific file name, assign it to the array function
        # note that FILE variable is 0-indexed so
        # for convenience we also began the task IDs with 0
file=${FILES[$SLURM_ARRAY_TASK_ID]}

BASE=$(basename "$file" | sed 's/.fastq.gz//')
echo "File $file"
echo "Base $BASE"
mkdir $BASE.fastQC

fastqc -o $BASE.fastQC --threads 20 $file >& $BASE.fastQC.out
```
```
sbatch 01_run_fastqc.qsh
```

3. Run MultiQC (v1.0.dev0)
```
conda activate multiqc
multiqc .
```

4. Remove the `.err` & `.out` array files since they're not needed.

</details>
</p>

<details><summary> 05. STAR (v2.7.11b) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/05_STAR`

1. Link the gff3 annotation file from Sphinx to Isaac
```
mkdir dd_genome_index
cd dd_genome_index
scp 'lwy647@sphinx.ag.utk.edu:/pickett_sphinx/projects/lwy647/DisculaDestructiva_Annotation/04_BRAKER/braker_outputs/dd.gff3' .
```

2. Symlink the reference genome I created.
```
# In the dd_genome_index directory:
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/12_tgsgapcloser/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs .

# I'm just renaming for my own sake
mv dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta
```

3. Index genome
```
nano 01_index_genome.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_star
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

/lustre/isaac/proj/UTK0032/sniece/software/STAR/STAR-2.7.11b/bin/Linux_x86_64_staic/STAR \
        --runMode genomeGenerate \
        --genomeDir dd_genome_index \
        --genomeSAindexNbases 11 \
        --genomeFastaFiles ./dd_genome_index/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta \
        --runThreadN 40 \
        --sjdbGTFfile ./dd_genome_index/dd.gff3 \
        --sjdbGTFtagExonParentTranscript Parent \
        --sjdbOverhang 146
```
```
sbatch 01_index_genome.qsh
````

4. Map RNAseq reads to reference genome.
```
mkdir rna_reads
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/03b_bbduk_trimming/bbduk_out/*retrimmed.fastq.gz .
```
```
nano 02_STAR_RNAseq_mapping.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_star_mapping
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=250G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

for R1 in ./rna_reads/*_R1_retrimmed.fastq.gz; do
  R2=$( sed 's/_R1/_R2/' <(echo $R1) )
  BASE=$( basename $R1 | sed 's/_R1_retrimmed.fastq.gz//g')

/lustre/isaac/proj/UTK0032/sniece/software/STAR/STAR-2.7.11b/bin/Linux_x86_64_static/STAR \
        --genomeDir dd_genome_index \
        --readFilesIn $R1 $R2 \
        --readFilesCommand zcat \
        --outFileNamePrefix ${BASE}. \
        --outSAMtype BAM SortedByCoordinate \
        --runThreadN 40 \
        --limitBAMsortRAM 237374182400 \
>& star_${BASE}.out
done
```

I had to increase the maximum number of open file descriptors. STAR required a higher limit than the current setting.
```
## Check the current limit
ulimit -n
# 1024

## Change limit
ulimit -n 4096
```
```
sbatch 02_STAR_RNAseq_mapping.qsh
```

* Here is an example of some of the mapping stats from the `AS111_1PDA_combined.Log.final.out` file:
```
                                 Started job on |	Jun 18 09:33:34
                             Started mapping on |	Jun 18 09:33:39
                                    Finished on |	Jun 18 09:39:52
       Mapping speed, Million of reads per hour |	320.91

                          Number of input reads |	33249390
                      Average input read length |	292
                                    UNIQUE READS:
                   Uniquely mapped reads number |	30462601
                        Uniquely mapped reads % |	91.62%
                          Average mapped length |	291.08
                       Number of splices: Total |	12090502
            Number of splices: Annotated (sjdb) |	10615722
                       Number of splices: GT/AG |	11714833
                       Number of splices: GC/AG |	217369
                       Number of splices: AT/AC |	1597
               Number of splices: Non-canonical |	156703
                      Mismatch rate per base, % |	0.34%
                         Deletion rate per base |	0.01%
                        Deletion average length |	1.51
                        Insertion rate per base |	0.00%
                       Insertion average length |	1.42
                             MULTI-MAPPING READS:
        Number of reads mapped to multiple loci |	395165
             % of reads mapped to multiple loci |	1.19%
        Number of reads mapped to too many loci |	161725
             % of reads mapped to too many loci |	0.49%
                                  UNMAPPED READS:
  Number of reads unmapped: too many mismatches |	0
       % of reads unmapped: too many mismatches |	0.00%
            Number of reads unmapped: too short |	2228175
                 % of reads unmapped: too short |	6.70%
                Number of reads unmapped: other |	1724
                     % of reads unmapped: other |	0.01%
                                  CHIMERIC READS:
                       Number of chimeric reads |	0
                            % of chimeric reads |	0.00%
```

* Uniquely mapped reads:
```
for file in *.Log.final.out; do result=$(grep "Uniquely mapped reads %" "$file"); echo "$file: $result"; done
```
```
AS111_1OAK_combined.Log.final.out:                         Uniquely mapped reads % |	87.85%
AS111_1PDA_combined.Log.final.out:                         Uniquely mapped reads % |	91.62%
AS111_2OAK_combined.Log.final.out:                         Uniquely mapped reads % |	90.01%
AS111_2PDA_combined.Log.final.out:                         Uniquely mapped reads % |	90.80%
AS111_3OAK_combined.Log.final.out:                         Uniquely mapped reads % |	90.74%
AS111_3PDA_combined.Log.final.out:                         Uniquely mapped reads % |	91.68%
VA17B_1OAK_combined.Log.final.out:                         Uniquely mapped reads % |	0.80%
VA17B_1PDA_combined.Log.final.out:                         Uniquely mapped reads % |	0.98%
VA17B_2OAK_combined.Log.final.out:                         Uniquely mapped reads % |	0.89%
VA17B_2PDA_combined.Log.final.out:                         Uniquely mapped reads % |	1.10%
VA17B_3OAK_combined.Log.final.out:                         Uniquely mapped reads % |	0.93%
VA17B_3PDA_combined.Log.final.out:                         Uniquely mapped reads % |	1.06%
WAP31_1OAK_combined.Log.final.out:                         Uniquely mapped reads % |	82.75%
WAP31_1PDA_combined.Log.final.out:                         Uniquely mapped reads % |	82.29%
WAP31_2OAK_combined.Log.final.out:                         Uniquely mapped reads % |	80.08%
WAP31_2PDA_combined.Log.final.out:                         Uniquely mapped reads % |	80.72%
WAP31_3OAK_combined.Log.final.out:                         Uniquely mapped reads % |	54.98%
WAP31_3PDA_combined.Log.final.out:                         Uniquely mapped reads % |	82.07%
```

*** Notes about my STAR mapping ***

* In general, my AS111 and WAP31 isolates mapped pretty good to my AS111 reference genome. However, the VA17B isolates did not - the avg % of uniquely mapped reads was 0.96%. I think this is because AS111 & WAP31 are both Discula destructiva, whereas VA17B is Juglanconis japonica, which is a different family. I think it might just be too far diverged from D. destructiva in order to map well to my AS111 reference genome. This is a documented issue people have had with low STAR mapping rates, and there's not much you can do other than trying a different aligner that might be able to handle the divergence a little better or just using a different reference genome. All that said, I'm going to just move forward with these results.


</details>
</p>

<details><summary> 06. featureCounts (v2.0.6) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/06_featureCounts`

1. Symlink the bam files generated from STAR and the GFF3 file.
```
ln -s ../05_STAR/*.bam .
ln -s ../05_STAR/dd_genome_index/dd.gff3 .
```

2. Install featureCounts
```
conda create -n featurecounts
conda activate featurecounts
conda install -c bioconda -c conda-forge subread=2.0.6

# Path to featurecounts
# /nfs/home/lwy647/.conda/envs/featurecounts/bin/featureCounts
```

3. File renaming

I first wanted to rename the files so they did not have the "_combined" part in the names and the reps would be separated by underscores. This is for the DESeq2 R script in the next step.
```
nano file_renaming.qsh
```
```
for file in *combined.Aligned.sortedByCoord.out.bam; do
    # Extract the base name and the extension
    base=$(basename "$file" .Aligned.sortedByCoord.out.bam)
    
    # Remove the "_combined" part
    new_base=$(echo "$base" | sed 's/_combined//')
    
    # Rearrange the components of the base name
    new_base=$(echo "$new_base" | awk -F_ '{print $1"_"$3"_"$2}')
    
    # Construct the new file name
    new_file="${new_base}.Aligned.sortedByCoord.out.bam"
    
    # Rename the file
    mv "$file" "$new_file"
    
    # Print the renaming operation for confirmation
    echo "Renamed: $file to $new_file"
done
```
```
bash file_renaming.qsh
````

4. Run featureCounts

```
nano 01_run_featureCounts.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_featureCounts
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate featurecounts

# Run featureCounts and save the output to an individual file
featureCounts \
        -p \
        -s 2 \
        -T 30 \
        -t gene \
        -g ID \
        -F GTF \
        -a dd.gff3 \
        -o combined.counts.txt \
        *bam
```
```
sbatch 01_run_featureCounts.qsh
```
* this will output a `counts.txt` & `counts.txt.summary` file. The `counts.txt` file will be used for DESeq2.

</details>
</p>

<details><summary> 07. DESeq2 </summary>
<p>

This will be done in R Studio

1. Before performing RNA-Seq exercises, you'll need the following software and packages on your device
```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")
BiocManager::install("tximport")
BiocManager::install("GenomicFeatures")
BiocManager::install("clusterProfiler")
BiocManager::install("pathview")
BiocManager::install("enrichplot")

install.packages("tidyverse")
install.packages("pheatmap")
```

2. Secure copy the count files from featureCounts to your local drive
```
# In your local drive:
scp 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/06_featureCounts/combined.counts.txt' .
```

3. Wherever you end up copying the counts file, you'll need to modify the path to this folder in the R script in the following line to reflect where on your computer the files are located:
```
setwd("~/Desktop/dd_rnaseq/read_counts/")
```

4. I'm copying the `DESeq_STAR.R` script that Ryan used in his most recent RNAseq workshop. I saved the R script to the same directory as my count files: `~/Desktop/dd_rnaseq/read_counts/`
```
## Install the packages but then comment them out after
# install.packages("BiocManager")
# BiocManager::install("DESeq2")
# BiocManager::install("tximport")
# BiocManager::install("GenomicFeatures")
# BiocManager::install("clusterProfiler")
# BiocManager::install("pathview")
# BiocManager::install("enrichplot")

install.packages("tidyverse")
install.packages("pheatmap")

library(DESeq2)
library(pheatmap)


setwd("~/Desktop/dd_rnaseq/deseq_dge/")

# open the featureCounts matrix as a matrix
counts <- read.table("combined.counts.txt", sep="\t", header=TRUE, row.names="Geneid")

# keep only the sample count columns
counts <- counts[, (ncol(counts)-17):ncol(counts)]

sample_id <- colnames(counts)
sample_id <- sapply(strsplit(sample_id, "[.]"), "[", 1)
colnames(counts) <- sample_id
counts <- as.matrix(counts)

# create a sample dataframe where sample ids are in the SAME ORDER as counts matrix above
treatment <- sapply(strsplit(sample_id, "_"), "[", 2)
rep <- sapply(strsplit(sample_id, "_"), "[", 3)
samples <- data.frame(sample_id, treatment, rep)
rownames(samples) <- samples$sample_id
samples <- samples[, -1]

# create a DESeq object from our matrix
dds <- DESeqDataSetFromMatrix(countData = counts,
                              colData = samples,
                              design = ~ treatment)

# run the DESeq!
dds <- DESeq(dds)
plotDispEsts(dds)

rld <- rlog(dds, blind = FALSE)
plotPCA(rld, intgroup = c("treatment"))

res <- results(dds, alpha = 0.05, contrast = c("treatment", "OAK", "PDA"))
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]
write.csv(res_ord, file="star_featurecounts_results.csv")
summary(res)
plotMA(res, ylim=c(-10, 10))

res_sig <- as.data.frame(res[ which(res$padj < 0.05),])
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)),]

write.csv(res_sig, file="star_featurecounts_sig_results.csv")
summary(res_sig)

# these steps can be used to find individual points on the graph
# after running "identify", click on the plot, then hit "finish" button in top right of plot
plotMA(res, ylim=c(-10, 10))
idx <- identify(res$baseMean, res$log2FoldChange)
rownames(res)[idx]


# optional volcano plot
# BiocManager::install("apeglm")
# BiocManager::install("EnhancedVolcano")
library(apeglm)
library(EnhancedVolcano)
library(ggpubr)

EnhancedVolcano(res, x = 'log2FoldChange',
                lab = row.names(res),
                pCutoff = 1e-100,
                FCcutoff = 2,
                y = 'padj',)

# create a plot for a single gene
plotCounts(dds, gene="g9869", intgroup="treatment")

# create a heatmap
# first run vst (quickly estimate dispersion trend and apply a variance stabilizing transformation)
vsd <- vst(dds)

mat <- assay(vsd)[ head(order(-abs(res$log2FoldChange)), 20), ]
mat <- mat - rowMeans(mat) 
mat <- data.frame(mat)

pheatmap(mat, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=TRUE)
```

summary
```
out of 10211 with nonzero total read count
adjusted p-value < 0.05
LFC > 0 (up)       : 162, 1.6%
LFC < 0 (down)     : 78, 0.76%
outliers [1]       : 0, 0%
low counts [2]     : 2572, 25%
(mean count < 38)
[1] see 'cooksCutoff' argument of ?results
[2] see 'independentFiltering' argument of ?results
```

summary(res_sig)
```
    baseMean        log2FoldChange       lfcSE             stat       
 Min.   :   51.06   Min.   :-8.616   Min.   :0.3549   Min.   :-7.674  
 1st Qu.:  167.86   1st Qu.:-2.253   1st Qu.:0.6719   1st Qu.:-3.393  
 Median :  417.31   Median : 2.717   Median :0.8672   Median : 3.451  
 Mean   : 1266.41   Mean   : 1.300   Mean   :0.8464   Mean   : 1.438  
 3rd Qu.: 1128.85   3rd Qu.: 3.764   3rd Qu.:1.0249   3rd Qu.: 4.246  
 Max.   :22453.13   Max.   : 7.441   Max.   :1.3562   Max.   : 7.640  
     pvalue               padj          
 Min.   :0.000e+00   Min.   :0.0000000  
 1st Qu.:2.603e-06   1st Qu.:0.0003252  
 Median :1.214e-04   Median :0.0076971  
 Mean   :3.461e-04   Mean   :0.0137734  
 3rd Qu.:5.783e-04   3rd Qu.:0.0245071  
 Max.   :1.548e-03   Max.   :0.0492834
```


</details>
</p>