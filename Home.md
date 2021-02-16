# First you need to QC your reads: trim, remove human, remove low entropy

### FORMAT SAMPLE NAMES AND LIST
 * Format your sequencing files so the names have forward as 1 and reverse as 2, examples: 
   - Control_T0_fwd.fastq and Control_T0_rev.fastq
   - Toxin-Day5_fwd.fastq.gz and Toxin-Day5_rev.fastq.gz
 * LIST the sample names each on a new line in a simple text file, save as "file_list.txt"
   - Examples:
     <br>Control_T0
     <br>Control_T5
     <br>Toxin-10mM_T0
     <br>Toxin-10mM_T5

**NOTE: If you did deep sequencing, having >80M reads per sample, it will cause problems.
Split up the files to ~50M reads per file (eg. with the "split" command), and put those in your "file_list.txt". You'll be merging the contigs later, so it won't matter. Make sure you put an "_" between the sample name and the split number.
   - Examples:
     <br>Sample1_T0_sp1 
     <br>Sample1_T0_sp2
     <br>Zinc1_T0_a 
     <br>Zinc1_T0_b
     <br>Zinc1_T0_c

### DO READ QC AND ALIGNMENT
>     while read i;
>           do echo -n "doing $i ";
>            
>           #trim reads
>           ** adjust the trim parameters as needed
>           comics TrimmomaticPE -threads 40 -summary ${i}_trim.log \
>           ${i}_fwd.fastq.gz ${i}_rev.fastq.gz \
>           ${i}_T_fwd.fastq.gz ${i}_TUNP_fwd.fastq.gz \
>           ${i}_T_rev.fastq.gz ${i}_TUNP_rev.fastq.gz \
>           ILLUMINACLIP:TruSeq3-PE.fa:2:30:10:1:true LEADING:3 TRAILING:3 MINLEN:50;
>            
>           #remove human
>           comics bbmap minid=0.90 ref=GRCh38.p13.genome.fa.gz statsfile=${i}_mapNH.log \
>           in1=${i}_T_fwd.fastq.gz in2=${i}_T_rev.fastq.gz \
>           outu1=${i}_TNH_fwd.fastq.gz outu2=${i}_TNH_rev.fastq.gz;
>           
>           #remove low entropy
>           perl RemovePolyPairs.pl ${i}_TNH_fwd.fastq.gz ${i}_TNH_rev.fastq.gz 100 ${i}_TNHNR_fwd.fastq.gz ${i}_TNHNR_rev.fastq.gz;
>           
>           #clean-up old files
>           rm ${i}_*_TNH_*.fastq*;
>           rm ${i}_*_TUNP_*.fastq*;
>     done < file_list.txt;

Now you have high quality reads for your assembly step.<br>
* NOTE1: _do not use these reads for read depth or expression/quantification_. Use your trimmed or raw reads.

For Comparative Analysis
* fill in the design.matrix = the sample names and which group they belong (eg. control, disease-only, drug-only, disease+drug)</h5>
* fill in the contrast.matrix = each group and how you want them compared (eg. disease+drug vs drug-only)</h5>
* run the R analysis, described here: https://github.com/TealFurnholm/Metatranscriptome/blob/master/Metatranscriptome_Limma_R_Analysis.ipynb