Welcome to the ImageAnalysis wiki! This page is for keeping track of variables used in the script.


img: original image
images: 2x2 plot of merged and separate channels

_prethresholded channels_
red
blue
green

bwR: thresholded red channel
bw: thresholded blue channel  and green channel (depends on the block)

BWs: image of outlined SC's (red channel)

redFound: dataframe with 4 fields. PixelIdxList:
(redFound.PixelIdxList{1,1}  all of the pixel IDs. ( redFound.PixelIdxList{1,7} pixel list of the seventh object).

_adjusted images ?_
stretch
bwSmooth

*Note on Pixel ID Assignment
(Ithink) IDs are assigned for entire matrix in a 'z' structure. The path goes top Right down to the bottom, then moves over one column starts at the top and goes to the bottom. 
 
