Running the pipeline with 10X data is much like processing traditional GESTALT data; We just have to make a few tweaks along the way so that the pipeline understands where to find everything.

### Some assumptions:
1) GESTALT sequences were captured in a targeted-fashion, where you split the post cDNA elution and take ~1/2 (or 1/4, etc) to do a selective PCR with the GESTALT specific primer and the 10X barcode primer. The big assumption is that every read could match the target sequence, and generally will have the same sequencing layout.
2) We'll assume 10X v2 chemistry and read layout detailed here: https://teichlab.github.io/scg_lib_structs/methods_html/10xChromium3.html
3) We'll generally assume that sequencing was done to enough depth that true molecular captures rise up above the noise. It should be apparent if this is not the case.
4) We won't cover the process of matching against your cells; this is pretty straightforward, as the pipeline spits out the barcode sequences for each tagged GESTALT molecule.

## Step 1: setup your tearsheet