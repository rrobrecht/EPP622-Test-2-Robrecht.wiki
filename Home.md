# EPP622 Fall 2022 Test 2 by Rachel Robrecht

## Part 1: fastqc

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

## Part 2: skewer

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





 