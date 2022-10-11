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



 