Preprocessing involves turning the raw bam or FASTQ files acquired from a sequencing platform into the cell x gene matrices used to start single-cell analysis. Specifically, the raw transcripts are aligned to a reference transcriptome by a sequence alignment software.

For 10X scRNASeq, the standard 10x [cellranger](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/what-is-cell-ranger) pipeline is sufficient for most analyses. The 10x website includes comprehensive FAQs explaining how install and run cellranger. A summary is provided by the [Babraham institute](https://www.bioinformatics.babraham.ac.uk/training/10XRNASeq/Introduction.pdf). An introduction to understanding the 10x `bam` format itself is found [here](https://davetang.org/muse/2018/06/06/10x-single-cell-bam-files/)

An alternatives for sequence alignment is the [kallistobus pipeline](https://www.kallistobus.tools/), published [here](https://www.nature.com/articles/s41587-021-00870-2). The biggest advantage over cellranger is speed and ability to run on a desktop computer. The authors also suggest a slight improvement over 10x sequencing in regards to sequence mapping.

The choice of reference transcriptome to align transcripts to is also relevant. One recent (May 2022) [article](https://www.biorxiv.org/content/10.1101/2022.04.26.489449v1.article-info) stated to provide a scRNA-seq optimised transcriptomic reference. The issues claimed to be addressed were 1) reads mapping immediately 3’ to known gene boundaries due to poor 3’ UTR annotation; (2) intronic reads stemming from unannotated exons or pre-mRNA; (3) discarded reads due to gene overlaps. 


_Kane Foster (22-07-2022)_