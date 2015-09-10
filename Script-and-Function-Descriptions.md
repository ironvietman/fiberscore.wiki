**clean.m (Function)**  
Uses the result images from fiber_detect and removes unneeded fibers and crops 

**fiber_corr.m (Function)**  
Finds the Correlation coefficient, Standard deviation, normalized standard deviation, and average pixel intensity of pixel i,j with the rest of the rod

**fiberscore.m (Function)**
Program detects and segments fibers from the rest of the image. This is done using a rod kernal(mask)

**imtrim.m (Function)**  
Auto-crop an image like Photoshop's Edit>Trim feature, as of yet only grayscale imagse are supported. Copyright Alec Jacobson

**pix_displace.m (Function)**  
Given Kernal parameters, this function finds the shifts to build the rod kernel.

**fiber_classify (Script)**  
Reads in angles and lengths from fiber_quantify output and classify according to the key input text file using SVM
Requirements: outputs of fiber_detect

**fiber_clean (Script)**  
Uses the result images from fiber_detect and removes unneeded fibers and crops 
Requirements: outputs of fiber_detect

**fiber_detect (Script)**  
Reads in paths to images from input text file and implements fiberscore.
Requirements: none

**fiber_grid (Script)**  
Reads in filtered fiber images, separates them into a 3x3 grid and finds the orientation angles for each block
Requirements: output of fiber_clean

**fiber_grid_visual (Script)**  
Reads in 3x3 data for each image and display the histogram and images in 3x3 grid
Requirements: output of fiber_grid

**fiber_hist_visual (Script)**  
Reads in angles and lengths from fiber_quantify output and produces histograms for each set
Requirements: output of fiber_quantify

**fiber_number_analysis (Script)**  
Reads outputs from fiber_detect and varys the intensity threshold to find the optimal threshold for removing fibers. Also varying the minimum fiber length to find the optimal thrshold for removing fibers.
Requirements: output of fiber_detect

**fiber_quantify (Script)**  
Program uses isolated fiber images to calculate the length and angles
Requirements: output of fiber_detect

**fiber_visual (Script)**  
Display the output from fiber_detect and fiber_clean
Requirements: output of fiber_detect and fiber_clean