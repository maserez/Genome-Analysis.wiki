We start off with 2 sets of RNA sequences: **SRR4342137.1** & **SRR4342137.2** (taken from _D1_) and **SRR4342139.1** & **SRR4342139.2** (taken from _D3_); and 2 sets of DNA sequences: **SRR4342129.1** & **SRR4342129.2** (taken from _D1_) and **SRR4342133.1** & **SRR4342133.2** (taken from _D3_). These “.1” and “.2” refer to paired end reads and identify the respective forward and reverse.

## ASSESSMENT OF QUALITY
Although the DNA sequences had already undergone trimming, I employed FastQC to evaluate their quality. By running FastQC on the trimmed DNA sequences, insights into the quality of the bases, the length distribution of the sequences, and the presence of any overrepresented sequences were gained.

![image](https://github.com/maserez/Genome-Analysis/assets/129284184/9d4c03d7-87db-438c-a467-6a186e020757)
![image](https://github.com/maserez/Genome-Analysis/assets/129284184/9986c4ae-3586-4ef2-9a74-3cc518088459)

RNA sequences often contain quality-related issues such as adaptor contamination, contaminants, and low-quality bases. To address these concerns, I utilized FastQC to assess the quality of the raw RNA sequences. Running FastQC on these sequences allowed us to identify and characterize any existing quality-related problems, providing insights into potential preprocessing requirements for subsequent analysis steps.

![image](https://github.com/maserez/Genome-Analysis/assets/129284184/54d8b4d2-4b3f-4cb7-9122-e6f1378ab7b3) 
![image](https://github.com/maserez/Genome-Analysis/assets/129284184/f4c9c1e4-c093-4a43-850e-cb16f4107f8e)

## TRIMMING
Trimming is a crucial step of preprocessing that allows for the removal of adapter sequences (short DNA sequences introduced during library preparation to facilitate the sequencing process), standardize read length and increase quality overall. The raw RNA sequences were trimmed using Trimmomatic software by removing the adapter TruSeq3-PE, which was found following the original paper by Thrash to NCBI webpage. Trimmomatic also employs quality trimming algorithms to identify and remove bases with low-quality scores, ensuring that only high-quality bases are retained.

Following the trimming process, I performed a subsequent FastQC analysis to evaluate the impact of the trimming process on the quality of the data. By comparing the FastQC results before and after trimming, I was able to assess how the trimming process influenced the quality of the RNA sequences.

![image](https://github.com/maserez/Genome-Analysis/assets/129284184/347359b4-8af7-49f9-bc1e-2c6998d4bded)
![image](https://github.com/maserez/Genome-Analysis/assets/129284184/7efdef70-dfdc-4558-8765-47b963aaec05)

Comparing FastQC reports before and after trimming it becomes apparent that the overall quality of the RNA sequences improved significantly. While the raw sequences returned several “fail” and “warning” results: _[PASS]Basic Statistics, [FAIL]Per base sequence quality, [FAIL]Per tile sequence quality, [PASS]Per sequence quality scores, [WARNING]Per base sequence content, [WARNING]Per sequence GC content, [PASS]Per base N content, [PASS]Sequence Length Distribution, [WARNING]Sequence Duplication Levels, [FAIL]Overrepresented sequences, [FAIL]Adapter Content_, the trimmed sequences returned fewer “fail” messages: _[PASS]Basic Statistics, [PASS]Per base sequence quality, [WARNING]Per tile sequence quality, [PASS]Per sequence quality scores, [WARNING]Per base sequence content, [PASS]Per sequence GC content, [PASS]Per base N content, [WARNING]Sequence Length Distribution, [WARNING]Sequence Duplication Levels, [FAIL]Overrepresented sequences, [PASS]Adapter Content_.

## GENOME ASSEMBLY
Megahit was used for metagenomic assembly (meaning that it was performed on our DNA sequences). Megahit software that utilizes De Bruijn graph-based algorithms to assemble short DNA reads into longer contigs, thus allowing the representation of the original genomic sequences of the organisms present in each sample.

The output of megahit was divided into two assembles: SRR4342129 and SRR4342133, respectively.
The options used for this analysis, as recorded in options.json file, were:

![image](https://github.com/maserez/Genome-Analysis/assets/129284184/dfa42a7b-886a-4587-8220-c32f1c062c01)

* 	"min_contig_len": 200: This sets the minimum length of contigs that will be reported in the final output. Contigs shorter than this value will be discarded.
* 	"k_min": 21, "k_max": 141, "k_step": 10, "k_list": [21, 29, 39, 59, 79, 99, 119, 141], "auto_k": true: Size of the k-mers (short, overlapping fragments of the reads) used in the assembly process.
* 	"min_count": 2: This is the minimum abundance for a k-mer to be included in the graph.

Megahit output was:

![image](https://github.com/maserez/Genome-Analysis/assets/129284184/7fcddf75-dc32-48e1-9835-2b6996444672)
