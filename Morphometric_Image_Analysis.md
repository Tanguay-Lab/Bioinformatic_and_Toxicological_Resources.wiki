# Morphometric Analysis of Zebrafish Images
ImageJ macros and R scripts used to measure and analyze morphometric image data

<br>

## Citation
Please cite the following if you use information or files from this repository:

<br>

>Garcia GR, Shankar P, Dunham CL, Garcia A, La Du JK, Truong L, Tilton SC, and Tanguay RL. (2018). [Signaling events downstream of AHR activation that contribute to toxic responses: The functional role of an AHR-dependent long noncoding RNA (*slincR*) using the zebrafish model](https://github.com/Tanguay-Lab/Manuscripts/wiki/Garcia_2018_Environ_Health_Persp). *Environmental Health Perspectives*. **126**(11): 117002. doi:[10.1289/EHP3281](https://doi.org/10.1289/EHP3281).
<br>

## ImageJ Macros
### [Customized Set Origin Tool](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Customized_Set_Origin_Tool.ijm)
* Use this ImageJ macro to set the origin of an image on click
* The point will be set as (0,0) on an (x,y) pixel-based coordinate system
* Use this to mark a position on your image
* Modified to work with the [Customized Click Coordinates Tool](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Customized_Click_Coordinates_Tool.ijm)

### [Customized Click Coordinates Tool](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Customized_Click_Coordinates_Tool.ijm)
* With each click onto an image, the x, y coordinates of the point are written into the "Results" window 
* Once you have used the above [Customized Set Origin Tool](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Customized_Set_Origin_Tool.ijm) to mark a position on your image, use this [Customized Click Coordinates Tool](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Customized_Click_Coordinates_Tool.ijm) to measure the distance in pixels to another point of interest by clicking on another area in the image
* NOTE: You must go back and forth between the two tools to measure different distances (reclick on the [Customized Set Origin Tool](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Customized_Set_Origin_Tool.ijm) to reset the origin before using the [Customized Click Coordinates Tool](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Customized_Click_Coordinates_Tool.ijm) to measure and record another distance
* Once you have a table of distances, you can use the below R code ([Cartilage Morphometrics Scatterplots](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Cartilage_morphometrics.R)) to visualize the data
* The point can be also marked in the image (destructively)
* This tool can handle scaled images (also with nontrivial pixel aspect ratio) 
* Double click on the tool icon to display the options dialog box
* The "Invert Y" option in Analyze > Set Measurements is supported
* This ImageJ macro has been modified to work with the [Customized Set Origin Tool](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Customized_Set_Origin_Tool.ijm)

<br>

## R Script
### [Cartilage Morphometrics Scatterplots](https://github.com/Tanguay-Lab/Manuscripts/blob/main/Garcia_et_al_(2018)_Environ_Health_Persp/Files/Cartilage_morphometrics.R)
* R script for creating scatterplots of morphometric data

<br>

## Additional Files
### [Example Morphometric Data](https://github.com/Tanguay-Lab/Bioinformatic_Resources/blob/main/Files/Morphometric_Image_Analysis/Cart_data_8_11_17_b.txt)
* Data collected using the above ImageJ macros and subsequently analyzed with the above R script to produce Figure 4A from [Garcia *et al.*](https://doi.org/10.1289/EHP3281)

<br>

<p align="center">
  <img width="80%" src="https://ehp.niehs.nih.gov/cms/asset/3773d39f-290b-47d9-baac-f664ef472576/ehp3281_f4.jpg" title='Figure 4. Effect of 1 ng/mL TCDD on the developing jaw after treatment of control and slincR morphants (Garcia et al. 2018)'/>
</p>

Figure 4. Effect of 1 ng/mL TCDD on the developing jaw after treatment of control and *slincR* morphants ([Garcia *et al.*](https://doi.org/10.1289/EHP3281))

<br>

***

Copyright © 2018 Garcia, Shankar, Dunham, Garcia, La Du, Truong, Tilton, and Tanguay. 