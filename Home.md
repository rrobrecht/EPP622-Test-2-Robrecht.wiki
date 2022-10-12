# EPP622 Fall 2022 Test 2 by Rachel Robrecht

## Part 1: Quality check with fastqc

After logging in to Sphinx, the first step is to create a directory for myself. In `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/` I did the following:

```
mkdir rrobrech
cd rrobrech
mkdir 1_fastqc
cd 1_fastqc
```

In that directory, I created a symbolic link to the four libraries we're using for this test.

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta_test2/*fastq
```

Then, I loaded `fastqc` with this command:

```
spack load fastqc
```

fastqc is a program that will let me examine the quality of the base calls in these libraries, which will provide helpful information for trimming purposes. To run fastqc on all this files, I used the following for loop:

```
for x in *.fastq`
do
fastqc $x
done
```

The next step was to examine the `.html` documents. I opened another terminal window to do the following:

```
scp 'rrobrech@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/1_fastqc/*html' ./
```

Then, I opened those documents on my own computer to examine them. You can see those results in the accompanying Word document.

Also, I wanted to see how many reads there were in these files before trimming. To do this, I used a command that counted the number of lines in the file and divided it by 4, which is how many lines each sequence takes up:

```
expr $(cat SRR6922141_1.fastq | wc -l) / 4
expr $(cat SRR6922185_1.fastq | wc -l) / 4
expr $(cat SRR6922187_1.fastq | wc -l) / 4
expr $(cat SRR6922236_1.fastq | wc -l) / 4
```
The results of this were:

```
1148398
1315096
1081747
977855
```

respectively

## Part 2: Trimming with skewer

In `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/`:

```
mkdir 2_skewer
cd 2_skewer
```

I created another symbolic link to the libraries.

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta_test2/*fastq
```

`skewer` is a program used to trim the ends of reads. Here is the code I used with it:

```
/sphinx_local/software/skewer/skewer -t 2 -l 95 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 SRR6922141_1.fastq -o SRR6922141
/sphinx_local/software/skewer/skewer -t 2 -l 95 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 SRR6922185_1.fastq -o SRR6922185
/sphinx_local/software/skewer/skewer -t 2 -l 95 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 SRR6922187_1.fastq -0 SRR6922187
/sphinx_local/software/skewer/skewer -t 2 -l 95 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 SRR6922236_1.fastq -o SRR6922236
```

Each of those commands ran `skewer` on a different library. The nucleotide sequence is the adapter sequence used by Illumina which would be trimmed. `-l` indicates the minimum sequence length to keep, and `-Q` indicates the minimum quality score for a nucleotide to be kept. This produced files ending in `-trimmed.fastq`

I wanted to see the number of reads there were in these files after trimming. To do this, I used the following code:

```
expr $(cat SRR6922141-trimmed.fastq | wc -l) / 4
expr $(cat SRR6922185-trimmed.fastq | wc -l) / 4
expr $(cat SRR6922187-trimmed.fastq | wc -l) / 4
expr $(cat SRR6922236-trimmed.fastq | wc -l) / 4
```

The results here were (respectively):

```
1068311
1254903
993372
928913
```

That's still a lot of reads, but this tracks because the numbers are lower than they were before trimming.

### fastqc again!

It was time to run fastqc on the newly trimmed libraries. Similar to before, I did a for loop:

```
for x in *trimmed.fastq`
do
fastqc $x
done
```

Then, I copied those files to my computer and check their quality (see word doc for screenshots)

```
scp 'rrobrech@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/2_skewer/*html' ./
```


## Part 3: Read mapping with bwa

In `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/` I created a new directory and went into it:

```
mkdir 3_bwa
cd 3_bwa
```

Before read mapping, I needed to have a copy of the reference genome. First I made a directory in `3_bwa` to put it in:

```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
```

Then, I needed to make a symbolic link to the reference genome:

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .
```

In the `3_bwa` folder, I also needed to symbolically link my trimmed `.fastq` files:

```
cd ..
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/2_skewer/*trimmed.fastq .
```

To load bwa and samtools:

```
spack load bwa
spack load samtools@1.9%gcc@8.4.1
```

To do the read mapping, I wanted to create a loop. This one's a bit more complex, so I created a `.sh` file with a script to run:

```
spack load nano
nano bwa.sh
```
In this file, I wrote the following code:

```
for file in *-trimmed.fastq
do
    basename=$(echo "$file" | sed 's/-trimmed.fastq//')
    echo $file
    echo $basename

    bwa mem -t 6 \
    solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
    ${basename}-trimmed.fastq \
    | samtools view -bSh \
    | samtools sort \
    -@ 3 -m 4G \
    -o ${basename}_sorted.bam


done
```

Here, I've used `samtools` to convert the output from a SAM to BAM file with `samtools view -bSh` BAM files are a compressed version of SAM files that take up much less space.

To execute it, I used the command:

```
bash bwa.sh
```

Next, I used `flagtools` to view the stats of these files. To do this, I first made a file `stats.sh` to write the command in:

```
nano stats.sh
```

The file contained:

```
for file in *.bam
do
    basename=$(echo "$file" | sed 's/_sorted.bam//')
    echo $file
    echo $basename

samtools flagstat $file > ${basename}_sorted.stats

done
```

To run this command, I used 

```
bash stats.sh
```

The resulting stats can be seen in the accompanying word document.

## Part 4: Identifying Variants with GATK

To begin, I had to add read groups to the `.bam` files. First, I loaded `java` and `samtools`.

```
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9 
```

Then, I needed to used picard tools to add read groups. I wanted to make a loop to do this, so I created a file to do that.

```
nano picard.sh
```

I added the following code to the file:

```
for x in *_sorted.bam
do
        BASE=$( basename $x | sed 's/_sorted.bam*//g' )
        echo "BASE $BASE"
        
	java -jar /pickett_shared/software/picard-2.27.4/picard.jar \
		AddOrReplaceReadGroups \
		I=${BASE}_sorted.bam \
		O=${BASE}_sorted.RG.bam \
		RGSM=$BASE \
		RGLB=$BASE \
		RGPL=illumina \
		RGPU=$BASE
	samtools index ${BASE}_sorted.RG.bam
done
```

To run this, I used:

```
bash picard.sh
```

Moving on, I created a new directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/`

```
mkdir 4_gatk
cd 4_gatk
```

In this directory, I needed to symbolically link to the `.RG.bam` files and the `.bai` files, as well as the reference genome. I did this with the following commands:

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/3_bwa/*.RG.bam .
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/3_bwa/*.bai .
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta .
```

Using `gatk`, I created made the reference sequence compatible:

```
/pickett_shared/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R UNIL_Sinv_3.0.fasta
```

This outputs a .dict file. The next command makes a `.fai` file, which is a surprise tool that will help us later.

```
samtools faidx UNIL_Sinv_3.0.fasta
```

Moving on, it's variant calling time! I also did this in a loop, creating a file called `vcf.sh`

```
nano vcf.sh
```

In it, I put:

```
for x in *_sorted.RG.bam
do
        BASE=$( basename $x | sed 's/-trimmed_sorted.RG.bam*//g' )
        echo "BASE $BASE"

/pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I $x \
        -O ${BASE}.vcf

done
```

To run it, I did:

```
bash vcf.sh
```

This took a long time. When completed, I had `.vcf` files for all of my libraries. These files will show the points of variation (SNPs, or indels) in the reads when compared to the reference sequence. Using `less`, I noted one of these SNPs in SRR6922141, the info for which can be seen below:

```
NC_052664.1     18991132        .       G       A       796.06  .       AC=2;AF=1.00;AN=2;DP=18;ExcessHet=0.0000;FS=0.000;MLEAC=2;MLEAF=1.00;MQ=60.00;QD=29.10;SOR=5.892        GT:AD:DP:GQ:PL  1/1:0,18:18:54:810,54,0
```

I also wanted to count the number of variants in my files. To do this, I used the following commands:

```
grep -v '#' SRR6922141_sorted.RG.bam.vcf | wc -l
grep -v '#' SRR6922185_sorted.RG.bam.vcf | wc -l
grep -v '#' SRR6922187_sorted.RG.bam.vcf | wc -l
grep -v '#' SRR6922236_sorted.RG.bam.vcf | wc -l
```

These commands count the number of lines in each file that do not start with #, which is what is used to mark headers in `.vcf` files. Each variant is its own line, so this should give the number of variants in each file. They are, respectively:

```
31156
22794
29085
21057
```

This number combines SNPs and indels. To determine how many of each there are is a bit more complicated. to start, I need to load `bcftools` and generate stats files for each sample.

```
spack load bcftools
bcftools stats SRR6922141_sorted.RG.bam.vcf > SRR6922141_sorted.RG.bam.vcf.stats.txt
bcftools stats SRR6922185_sorted.RG.bam.vcf > SRR6922185_sorted.RG.bam.vcf.stats.txt
bcftools stats SRR6922187_sorted.RG.bam.vcf > SRR6922187_sorted.RG.bam.vcf.stats.txt
bcftools stats SRR6922236_sorted.RG.bam.vcf > SRR6922236_sorted.RG.bam.vcf.stats.txt
```

This gives the following results:

```
SRR6922141: 27332 SNPs and 3838 indels
SRR6922185: 19653 SNPs and 3159 indels
SRR6922187: 25630 SNPs and 3466 indels
SRR6922236: 18112 SNPs and 2955 indels
```

### IGV time

To prepare to visualize these results in IGV, I needed to move some files to my computer. First, I opened a new terminal window, then I used the following commands to copy the files:

```
scp 'rrobrech@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/4_gatk/SRR6922141_sorted.RG.bam' .
scp 'rrobrech@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/4_gatk/SRR6922141_sorted.RG.bam.bai' .
scp 'rrobrech@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/4_gatk/SRR6922141_sorted.RG.bam.vcf' .
scp 'rrobrech@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/4_gatk/UNIL_Sinv_3.0.fasta.fai' .
scp 'rrobrech@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/4_gatk/UNIL_Sinv_3.0.fasta' .
```

These files were used on IGV to visualize the SNPs and reads from this specific sample, the results of which can be seen in the accompanying word doc. (Note the use of the `.fasta.fai` file, which I said would come in handy later. 

## Part 5: Bring it all together for extra credit with GATK

Time to do the same thing but for all of the samples combined this time! First I made a new directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/rrobrech/` and then I symbolically linked some things.

```
mkdir 5_gatk_combine
cd 5_gatk_combine
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta .
ln -s ../4_gatk/UNIL_Sinv_3.0.fasta.fai .
ln -s ../4_gatk/UNIL_Sinv_3.0.dict .
ln -s ../3_bwa/*_sorted.RG.bam .
ln -s ../3_bwa/*_sorted.RG.bam.bai .
```

With that, I needed to make some .g.vcf files, which will be able to be combined later. To do this, I made a file for a loop:

```
nano gvcf.sh
```

In it, I input the following code:

```
for x in *_sorted.RG.bam
do
        BASE=$( basename $x | sed 's/-trimmed_sorted.RG.bam*//g' )
        echo "BASE $BASE"

        /pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I $x \
        -O ${BASE}.g.vcf \
        -ERC GVCF \
        -bamout ${BASE}_sorted.RG.realigned.bam

done
```

Then, I ran it:

```
bash gvcf.sh
```

This is doing a similar thing as earlier with the regular `.vcf` files, where it's calling the SNPs and indels, but `.g.vcf` files can be used to compare samples and combine them into one file. This, once again, took a pretty long time. 

Next up, I used `CombineGVFs` to take those `.g.vcf` files and combine them. This was accomplished with the following code:

```
/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \
-R UNIL_Sinv_3.0.fasta \
-variant SRR6922141_sorted.RG.bam.g.vcf \
-variant SRR6922185_sorted.RG.bam.g.vcf \
-variant SRR6922187_sorted.RG.bam.g.vcf \
-variant SRR6922236_sorted.RG.bam.g.vcf \
-O ec_combined.g.vcf.gz
```

Next, I wanted to see how many variants were in this newly combined file. To do this, I had to do the following:

```
/pickett_shared/software/gatk-4.2.6.1/gatk --java-options "-Xmx10g" GenotypeGVCFs \
   -R UNIL_Sinv_3.0.fasta  \
   -V ec_combined.g.vcf.gz \
   -O ec_combined.vcf.gz
```

This produced a file that showed possible genotypes across all samples, and will show the total number of variants. Using `bcftools` again, I created a stats file to look at that information:

```
bcftools stats ec_combined.vcf.gz > ec_combined.vcf.stats.txt
```

Looking at that file with `cat`, I get the following information:

```
# SN	[2]id	[3]key	[4]value
SN	0	number of samples:	4
SN	0	number of records:	59869
SN	0	number of no-ALTs:	0
SN	0	number of SNPs:	52557
SN	0	number of MNPs:	0
SN	0	number of indels:	7442
SN	0	number of others:	0
SN	0	number of multiallelic sites:	1235
SN	0	number of multiallelic SNP sites:	137
```

Across all samples, there were 59869 different variants, with 52557 SNPs and 7442 indels. However, this still needed to be filtered for quality. Because I really didn't feel like typing this line by line, I created a file, `filter.sh`, and added to it the following:

```
/pickett_shared/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta  \
        -V ec_combined.vcf.gz \
        -O ec_combined.filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum" -filter "ReadPosRankSum < -8.0"
```

Then, I ran it using `bash filter.sh`

Once again, I needed to make a stats file. 

```
bcftools stats -f "PASS,." ec_combined.filtered.vcf >ec_combined.filtered.vcf.stats.txt
```

The above command has the addition of a `-f` flag, which excluded any lines marked in filtering as having not passed. Using `cat` on the `.txt` file, I got the following information:

```
# SN	[2]id	[3]key	[4]value
SN	0	number of samples:	4
SN	0	number of records:	41894
SN	0	number of no-ALTs:	0
SN	0	number of SNPs:	36851
SN	0	number of MNPs:	0
SN	0	number of indels:	5130
SN	0	number of others:	0
SN	0	number of multiallelic sites:	703
SN	0	number of multiallelic SNP sites:	83
```

From this, we can see that the filtering removed many variants for being low quality.
