## Background
* Genome Assembly GitHub: [https://github.com/ShadeNiece/DisculaDestructiva_GenomeAssembly-Annotation/wiki/Discula-destructiva-HiFi-Assembly-%5BUPDATED%5D](https://github.com/ShadeNiece/DisculaDestructiva_GenomeAssembly-Annotation/wiki/Discula-destructiva-HiFi-Assembly-%5BUPDATED%5D)
* Genome Annotation GitHub: [https://github.com/ShadeNiece/DisculaDestructiva_GenomeAssembly-Annotation/wiki/Discula-destructiva-Genome-Annotation](https://github.com/ShadeNiece/DisculaDestructiva_GenomeAssembly-Annotation/wiki/Discula-destructiva-Genome-Annotation)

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

<details><summary> 02. FastQC (v0.12.1) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/02_fastqc`

1. Symlink raw RNAseq reads
```
ln -s ../../raw_data/*.fastqc.gz .
```

2. Set up FastQC conda environment
```
conda create -n fastqc -c bioconda fastqc
conda activate fastqc
```

3. Run FastQC v0.12.1
```
nano run_fastqc.qsh
```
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
```
sbatch run_fastqc.qsh
```
* all slurm outputs can be removed after deletion

4. Run MultiQC v0.4
```
# within the same `02_fastqc` directory:
conda install  -c bioconda multiqc
multiqc .
```
* This will produce a directory named `multiqc_report_data` and an html file named `multiqc_report.html` that I'm going to copy over to my desktop and look at.

5. Copy MultiQC output to desktop
```
# In personal computer terminal:
scp 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/01_fastqc/multiqc_report.html' .
open multiqc_report.html
```

Here are some of the plots, which I'm happy with!

![fastqc_sequence_quality_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/d5c63621-ebe6-41b0-bf91-604aca8db15d)

![fastqc_per_seq_quality_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/8560cc11-89cb-4eb1-ab50-146889503a45)

![fastqc_adapter_content_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/0576a8a4-5916-4ca8-a762-ff2a43c436fc)

![fastqc_seq_dup_levels_plot](https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/2acf40ec-9747-43f2-a117-df8d444de8eb)


</details>
</p>

<details><summary> 03. STAR </summary>
<p>

1. Link the gff3 annotation file from Sphinx to Isaac
```
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/03_STAR/
mkdir dd_genome_index
cd dd_genome_index
scp 'lwy647@sphinx.ag.utk.edu:/pickett_sphinx/projects/lwy647/DisculaDestructiva_Annotation/04_BRAKER/braker_outputs/dd.gff3' .
```

2. Copy the masked genome
```
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_Annotation/03_STAR
cp dd_as111_100x_final_nu_final_mt_combined.fasta.masked ../../DisculaDestructiva_RNAseq/analysis/03_STAR/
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

/lustre/isaac/proj/UTK0032/sniece/software/STAR/STAR-2.7.11b/bin/Linux_x86_64_static/STA$
        --runMode genomeGenerate \
        --genomeDir dd_genome_index \
        --genomeSAindexNbases 12 \
        --genomeFastaFiles dd_as111_100x_final_nu_final_mt_combined.fasta.masked \
        --runThreadN 40 \
        --sjdbGTFfile ./dd_genome_index/dd.gff3 \
        --sjdbGTFtagExonParentTranscript Parent \
        --sjdbOverhang 149
```
```
sbatch 01_index_genome.qsh
````

4. Map reads
```
mkdir rna_reads
ln -s ../../01_read_renaming/*.fastq.gz .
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

for R1 in ./rna_reads/*_R1.fastq.gz; do
  R2=$( sed 's/_R1/_R2/' <(echo $R1) )
  BASE=$( basename $R1 | sed 's/_R1.fastq.gz//g')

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
```
sbatch 02_STAR_RNAseq_mapping.qsh
```

</details>
</p>