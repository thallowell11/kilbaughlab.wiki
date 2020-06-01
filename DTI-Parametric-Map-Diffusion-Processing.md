This procedure guide outlines processing for DTI files.

# Setup
## Applications

To begin, download the following applications:
* [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/windows/) to connect to optics Linux box
* [WinSCP](https://winscp.net/eng/download.php) for file transfers between PC and Linux box
* [ITK-SNAP](http://www.itksnap.org/pmwiki/pmwiki.php?n=Downloads.SNAP3) to view MRI images
* [SPM-12](https://www.fil.ion.ucl.ac.uk/spm/software/spm12/) for image processing
* [MATLAB](https://www.mathworks.com/downloads/) to run SPM-12
* [MRIcroGL](https://www.nitrc.org/projects/mricrogl) for importing and converting DICOM to compressed NIFTI files
* [WinZip](https://www.winzip.com/win/en/downwz.html) for extracting .gz files

## Connecting to Servers

### Connecting to optics Linux box
Open VNC Viewer. Enter the connection address
`158.130.31.19:10` 
When prompted, enter the password 
`**********` provided by Tiffany or other team member.

You will now be able to remotely access the linux workstation in the optics lab, which is equipped with all necessary MRI processing software.

### Transferring files to optics Linux box
Open WinSCP. On the left side of the screen you will see your computer and files. The screen will prompt connection to another server. 

Select File Protocol `SFTP` and enter the Host Name `158.130.31.19` with Port number `22`. 

Enter the username: `choptransfer` and the password `**********` provided by Tiffany or another team member.

The right side will now display the files on the linux machine and allow for direct transfers.

# DTI Processing

## Transfer and convert files
Using MRIcroGL, convert DICOM formatted files directly from MRI machine into compressed NIFTI and transfer to the linux box using WinSCP.

**ADD IN STEPS NDELSO**

## File preparation
Within each animal file, ensure that 6 files exist:
* 4D diffusion image: `annum_ep2d_DTI_30.nii.gz`
* T1 anatomical scan: `annum_t1_mpr_tra_iso.nii.gz`
* Bvalues file: `annum_ep2d_DTI_30.bval`
* Gradient vectors file:`annum_ep2d_DTI_30.bvec`
* Index for slice number: `index.txt`
* Acquired parameters: `acqparams.txt`

1. Begin by renaming the .bval and .bvec files to `bvals` and `bvecs` respectively with no extension.
2. Extract both .gz files into the animal folder.
3. Open the terminal find the animal number directory using `cd`.
4. Run fslmaths with –Tmean option on 4D diffusion image to generate averaged B0 image or nodif.

`fslmaths annum_ep2d_DTI_30.nii -Tmean nodif.nii`

4. Extract `nodif.nii.gz` to generate `nodif.nii` in animal folder.

## Processing files

1. Open MATLAB and change the path to the desired cohort folder to reduce navigation during processing.
2. Call `spm` from command line. Use `addpath('/home/choptransfer/Documents/MATLAB/spm12')` if prompted.
3. Open fMRI on the SPM-12 Menu.
4. Click `Display` to open the viewing portal. This will be used to reorient and overlay images throughout this process. Display will prompt you to select a file.

### Reorienting Images

1. Begin by reorienting the origin for the Pig Brain Atlas. This should ideally be set at the desired origin already, but open to double check origin placement. If needed, reset to the correct origin using the procedure below.

The Pig Brain Atlas may be found here: `/home/choptransfer/Documents/Analysis/Piglet_MRI_Atlas_V1.2/`. This folder also contains relevant ROIs for identifying structures later on.

2. Identify the small pocket of CSF posterior to the thalamus and the placement of the origin slightly anterior to the brain stem in the sagittal image below. We will use this model for reorienting all our images in this proccess
3. Now that the Atlas is reoriented, begin the reorienting process of acquired images by opening the T1 file `annum_t1_mpr_tra_iso.nii`. 
4. If needed, rotate the sagittal image (top right) by entering a value in radians into `pitch`. (Note: 1.5708 rad is 90 degrees). Click `Reorient` and `Done` to save. If desired, save the matrix for future reference (this is not required.)
5. Ensure that the image is centered within the frame. If not, use the `pitch`, `roll`, and `yaw` values to make small adjustments. Reorient each time a change is made. Note: pitch = nod head up and down; roll = rotate head side to side; yaw = shake head left to right.
6. Once the image is centered, locate an origin that matches the one in the Atlas above. Identify the small pocket of CSF and ensure that the vertical line in the sagittal plane is slightly anterior to the brain stem. Numbers will populate the `mm` panel.
7. After identifying the origin, enter the inverse of the numbers in the `mm` panel into the `right`, `forward`, and `up` boxes. (e.g. `mm: -1.3 -8.7 32.1` --> `right`: 1.3, `forward`: 8.7, `up`: -32.1). Reorient and return to the origin to confirm placement.

Repeat this process on the nodif image by clicking `Display` and opening `nodif.nii`.

![reorienting](https://user-images.githubusercontent.com/29443630/83045648-d9602100-a013-11ea-8188-ebdac87c1d54.png)


### Coregistering with Reference Image

This module aligns the newly oriented nodif and T1 images with the Piglet Atlas.

1. In the SPM menu, click the `Coregister` menu and select `Coregister: Estimate & Reslice`.  
2. In `Reference Image`, select the Piglet Atlas `Piglet_Averaged_Brain.nii`
3. In `Source Image`, select the T1 image `annum_t1_mpr_tra_iso.nii`
4. The other settings should mirror the image below. Once complete, click the green arrow in the top left corner to run the module. This will output a new T1 file with an `r` prefix.
5. Repeat this process with the `nodif.nii` image, again using the Piglet Atlas as the `Reference Image`.

**Note: this process should be completed in two separate coregistering runs to maximize the masking accuracy.**

![coregister](https://user-images.githubusercontent.com/29443630/82557921-9d701c00-9b3a-11ea-8a5d-3526267f6058.png)

### Image Calculation

This module identifies gray and white matter in the acquired images using Atlas files as reference.

1. In the SPM menu, click `ImCalc` to open the editor.
2. In `Input Images`, select these 3 files **in order**: 

    from `/home/chpotransfer/Documents/Analysis/Piglet_MRI_Atlas_V1.2/Tissue_Probability_Maps/` 
     1. `smooth_1mm_gray.nii` 
     2. `smooth_1mm_white.nii`
     3. from the animal folder: `rannum_t1_mpr_tra_iso.nii`(Note: this is rT1 - the T1 image registered in the atlas space)
3. Leave the `Output Filename` as output.
4. Select the animal folder as the `Output Directory`.
5. In `Expression`, copy and paste the expression `(i3.*(i1 +i2)) > 0.2` . This formula identifies skin and skull in the image and strips them from the analysis image.
6. Run the module by clicking the green arrow in the top left corner to generate the output file.

![imcalc](https://user-images.githubusercontent.com/29443630/82560337-3d2fa900-9b3f-11ea-908c-143c62df0622.png)

### Generating Masked Image

We will coregister the T1 mask `output.nii` onto the pixelated nodif image as a reference to generate a deskulled mask in the diffusion space.

1. In the SPM menu, click the `Coregister` menu and select `Coregister: Estimate & Reslice`.  
2. In `Reference Image` select the nodif image `nodif.nii`
3. In `Source Image` select the output image `output.nii`
4. In `Interpolation` select `Trilinear`. This will reduce the resolution of the mask within normal limits.
5. Click the green play button to run module and generate `routput.nii`

![routput](https://user-images.githubusercontent.com/29443630/82564493-db733d00-9b46-11ea-9a3f-47adaa6d33dc.png)


6. In ITK-SNAP, drop the nodif image `nodif.nii` as the `Main Image`. Auto-adjust the image contrast by right clicking the file name on the left hand side and selecting `Auto Adjust Contrast`.
7. From the animal folder, drop `routput.nii`and `Load as Segmentation`. This will overlay a red mask on the brain tissue, excluding skin and skull. Scroll through the image to ensure proper mask placement. If mask placement includes non-brain tissue or does not include some aspects of the brain, follow the steps below
     1. Select the brush in the top left corner. Adjust the shape to a circle and the size to 4. Use this tool as you scroll through the slices to add or remove sections of the image that may include injury, brain tissue, skull, etc.
     2. Once confident with masking, save the image with `Ctrl+S` or click `Segmentation` and save `routput.nii`.
 
![nodifroutput](https://user-images.githubusercontent.com/29443630/82578708-c1dbf080-9b5a-11ea-91f0-f809e0787fc9.png)

### Generate DTI Parameters

1. In the terminal, run an eddy correction on the newly masked T1 image

`eddy --imain=1442_ep2d_DTI_30.nii.gz --mask=routput --index=index.txt --acqp=acqparams.txt --bvals=bvals --bvecs=bvecs --out=ecc_dti`

2. Now run dtifit. This will output all of the DTI metrics in zipped folders.

`dtifit -k ecc_dti -o annum_dti -m routput -r bvecs -b bvals`

3. Extract `annum_dti_FA.nii.gz` and `annum_dti_MD.nii.gz` into the folder.

### Reorient and Coregister DTI Images

1. In SPM-12, open the newly extracted `annum_dti_FA.nii` in `Display` and follow the same [procedure for reorienting the origin](https://github.com/thallowell11/kilbaughlab/wiki/DTI-Parametric-Map-Diffusion-Processing#reorienting-images) as before.
2. Repeat reorientation with `annum_dti_MD.nii`.
3. Using `Coregister: Estimate & Reslice`, coregister each of the images individually with the Atlas. Once the images are selected, run each one separately with the `Filename prefix` as `f`. Combinations listed below.
     1. `Reference Image: Piglet_Averaged_Brain.nii`, `Source Image: annum_dti_FA.nii`
     2. `Reference Image: Piglet_Averaged_Brain.nii`, `Source Image: annum_dti_MD.nii`
     3. `Reference Image: Piglet_Averaged_Brain.nii`, `Source Image: nodif.nii`


### Apply ROI Mask and Export DTI Parameters

1. In ITK-SNAP, drag in `fannum_dti_FA.nii` and `fannum_dti_MD.nii` as Main Images.
2. Locate the `ROI_combined.nii` file in `/home/choptransfer/Documents/Analysis/Piglet_MRI_Atlas_V1.2/`. Drag into ITK-SNAP and `Load as Segmentation`.
3. A colored struture map will now overlay the FA and MD images. ROI labels can be found in the ROI_Labels.xlsx.
4. To export DTI parameters, click `Segmentation` then `Volume and Statistics`. This table can be copied and pasted into the data export template. 
