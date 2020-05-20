This procedure guide outlines processing for DTI files.

# Setup
## Applications

To begin, download the following applications:
* [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/windows/) to connect to optics Linux box
* [WinSCP](https://winscp.net/eng/download.php) for file transfers between PC and Linux box
* [ITK-SNAP](http://www.itksnap.org/pmwiki/pmwiki.php?n=Downloads.SNAP3) to view MRI images
* [SPM-12](https://www.fil.ion.ucl.ac.uk/spm/software/spm12/) for image processing
* [MatLab](https://www.mathworks.com/downloads/) to run SPM-12
* [MRIcroGL](https://www.nitrc.org/projects/mricrogl) for importing and converting DICOM to compressed NIFTI files

## Connecting to Servers

### Connecting to optics Linux box
Open VNC Viewer. Enter the connection address
`158.130.31.19:10` 
When prompted, enter the password 
`UPenn2012!`.

You will now be able to remotely access the linux workstation in the optics lab, which is equipped with all necessary MRI processing software.

