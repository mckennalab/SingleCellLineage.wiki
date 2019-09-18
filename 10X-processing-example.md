Running the pipeline with 10X data is much like processing traditional GESTALT data; We just have to make a few tweaks along the way so that the pipeline understands where to find everything.

### Some assumptions:
1) Your GESTALT sequences were captured in a targeted-fashion. You've split the post cDNA elution and take ~1/2 (or 1/4, etc) to do a selective PCR with the GESTALT specific primer and the 10X barcode primer. The big assumption is that every read could match the target sequence, and generally will have the same sequencing layout.
2) We'll assume 10X v2 chemistry and read layout detailed here: https://teichlab.github.io/scg_lib_structs/methods_html/10xChromium3.html
3) We'll generally assume that sequencing was done to enough depth that true molecular captures rise up above the noise. It should be quickly apparent if this is not the case.
4) We won't cover the process of matching against your cells; this is pretty straightforward, as the pipeline spits out the barcode sequences for each tagged GESTALT molecule.

## Step 1: setup your tearsheet

You should have fastq files with the something like the following layout: 
- R1 - 26 (or 28 for V3 chemistry) bases representing the cell barcode and UMI
- R2 - The sequencing of your GESTALT barcode, 5' -> 3'. The length can vary depending on sequencing kits
- I1 - 8 base sample index, you can ignore this if you only have one sample

The tearsheet then gets setup with your read 2 as the first fastq file (it contains what we want to map). We also move the read 1 to the second index slot as we'll just use that sequence to resolve unique molecules.

An example tearsheet is checked-into the repository in the following directory:
[10X example directory](https://github.com/aaronmck/SingleCellLineage/tree/master/tear_sheet_examples/10X_example)

## Step 2: run your data with some specific parameters

 java -Xmx4g -jar /app/queue.jar \
 -S /app/sc_GESTALT/pipelines/CRISPR_analysis_PE_V2.scala  \
 -i /app/sc_GESTALT/tear_sheet_examples/10X_example/crispr_tearsheet.txt \
 --aggLocation /var/www/html/test10Xdata/ \
 --expName test10Xdata \
 --eda /app/EDNAFULL.Ns_are_zero \
 -run \
 -resMemReqParam mfree \
 -s /app/sc_GESTALT/scripts/ \
 -b /app/bin/ \
 --scala "/usr/bin/scala -nocompdaemon" \
 **--noTree \
 --umiLength 26 \
 --primersToUse NONE \
 --minimumUMIReads 2 \
 --umiIndex index2**

The new additions are in bold at the bottom. 

First **--noTree** ensures that we don't generate a tree at the end of the process. 

**--umiLength** is set to 26 bases, telling the pipeline to treat all of 10X barcode and UMI as a unique sequence associated with the molecule. 

Here we set the minimum number of reads to 2 (**--minimumUMIReads**), as we've heavily downsampled the data to make the example quick to run (even then most sequences don't surpass this threshold). 

Lastly, with **--umiIndex** we tell the pipeline to look to the second index as the source of our 10X barcodes