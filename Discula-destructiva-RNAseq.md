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