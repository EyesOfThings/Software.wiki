# Index

1. [Introduction](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#introduction)  
1. [List of examples](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#list-of-examples)  
1. [Expected output](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#expected-output) 
1. [Benchmarks](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#benchmarks)   
1. [Optical flow example](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#optical-flow-example)  
   - [Introduction](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#introduction-1)  
   - [OpenCV iterative version](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#opencv-iterative-version)
   - [Example's explanation](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#examples-explanation)
   - [Demo videos](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples#demo-videos)  
  
# Introduction
  
This application runs several examples using the OpenCV library. In most cases, the user needs to check the results saved in the SD card. Assertions check some common execution errors.   
  
The contents of the testFiles folder (OpenCVTests) must be copied to the SD card (/mnt/sdcard/) resulting in mnt/sdcard/OpenCVTests. 
  
# List of examples  
  
1. Canny edge detector  
   1. Files required:  
      - File: /mnt/sdcard/OpenCVTests/data/nature.png   
   1. Output: 
      - File: /mnt/sdcard/OpenCVTests/results/resultEdge.png  
1. Haar-based Cascade Face Detector 
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/lena.png  
      - /mnt/sdcard/OpenCVTests/data/haarface.xml  
   1. Output: 
      - /mnt/sdcard/OpenCVTests/results/resultFaceDetection.png  
1. K-means algorithm  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/resultTestKmeans.png  
1. Contours
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/results/resultTestContours_1.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/resultTestContours_1.png  
      - /mnt/sdcard/OpenCVTests/results/resultTestContours_2.png  
1. Histogram/LUT  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/baboon.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/resultDemHist.png  
1. Delaunay Triangulation  
   1. Output:
      - /mnt/sdcard/OpenCVTests/results/delaunay/delaunay[n].png ([n]={0,1,2})  
      - /mnt/sdcard/OpenCVTests/results/delaunay/delaunay[n]_s.png ([n]={0,1,2})  
      - /mnt/sdcard/OpenCVTests/results/delaunay/voronoi.png  
1. testPyramidSegmentation  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/fruits.png   
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/resultPyramidSegmentation.png  
1. testSquareDetector  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/pic[n].png ([n]={1,2,3,4,5,6})  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/squares/ResultSquarespic[n].png ([n]={1,2,3,4,5,6})  
1. Watershed  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/fruits.png  
   1. Output:
      - /mnt/sdcard/OpenCVTests/results/resultWatershed.png  
1. Morphological Operations  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/baboon.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/morphology/baboon_E_OC.png  
      - /mnt/sdcard/OpenCVTests/results/morphology/baboon_E_ED.png  
      - /mnt/sdcard/OpenCVTests/results/morphology/baboon_R_OC.png  
      - /mnt/sdcard/OpenCVTests/results/morphology/baboon_R_ED.png  
      - /mnt/sdcard/OpenCVTests/results/morphology/baboon_C_OC.png  
      - /mnt/sdcard/OpenCVTests/results/morphology/baboon_C_ED.png  
1. Fourier  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/suit.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/dftres2.png  
1. Inpainting  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/lena.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/inpainted.png  
1. Min Area Rectangle  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/rectCircle.png  
1. Lucas Kanade  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/suit.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/LKDemo.png  
1. DOG  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/DunLoghaire_320x240.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/DOG.png  
1. Dilation  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/lena_512x512_luma.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/dilate2.png  
1. Harris Corners  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/lena_512x512_luma.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/cornerharris.png  
1. Median Filter  
   1. Files required:  
      - /mnt/sdcard/OpenCVTests/data/ref_chroma_median_out_512x512_P444_8bpp.png  
   1. Output:  
      - /mnt/sdcard/OpenCVTests/results/medianfilter.png  
  
# Expected output  
  
UART: Thread 1 created  
UART: Starting run  
UART: SD card mounted? 1  
UART: + Test 1 passed. OK  
UART: + Test 2 passed. OK  
UART: + Test 3 passed. OK  
UART: + Test 4 passed. OK  
UART: + Test 5 passed. OK  
UART: + Test 6 passed. OK  
UART: + Test 7 passed. OK  
UART: + Test 8 passed. OK  
UART: + Test 9 passed. OK  
UART: + Test 10 passed. OK  
UART: + Test 11 passed. OK  
UART: + Test 12 passed. OK  
UART: + Test 13 passed. OK  
UART: + Test 14 passed. OK  
UART: TEST 15 Usec CPU time: 181010  
UART: TEST 16 Usec CPU time: 574738   
UART: TEST 17 Usec CPU time: 1079811   
UART: TEST 18 Usec CPU time: 598534   
UART: Unmounting SD card...  
UART: Tests ended  
  
# Benchmarks  
  
The following examples of the MvCV library of the MDK have been implemented using OpenCV:  
  
1. SimpleCrossCompilableCVPipe  
1. SippTutC0  
1. testHWHarrisCorners  
1. testHwMedian  
  
The computational time in seconds used for the OpenCV version VS the MvCv version can be shown in the following graph:  
  ![benchmark](https://github.com/PruebasVisilab/limon/blob/master/img/benchmarks_MDKvsOpenCV.png)  
  
# Optical flow example  
  
## Introduction    
  
Optical flow is the pattern of apparent motion of image objects between two consecutive frames caused by the movement of object or camera. It is 2D vector field where each vector is a displacement vector showing the movement of points from the first frame to the second. 
  
The objective in this task is to obtain the functionality of Lucas-Kanade point tracking.  
    
## OpenCV iterative version  
  
OpenCV provides a sparse iterative version of the Lucas-Kanade optical flow in pyramids in a single function, **calcOpticalFlowPyrLK()**. To select the points to track, **goodFeaturesToTrack()** function is used. First, the algorithm takes the first frame, detects Harris corner points in it, and then iteratively tracks those points using Lucas-Kanade optical flow.  
  
**calcOpticalFlowPyrLK()** receives the previous frame, previous points and the
next frame, returning the next points along with status numbers which have a
value of 1 if next point was found, and zero otherwise. In the next step, these
points are passed as previous points.  
  
## Example's explanation  
  
This example takes around 2 seconds to calculate the initial points, and 0.35 seconds for each new picture in the included picture example. Changing the parameters and depending on the configuration necessary for its application, these values can be reduced up to 1 second for the initial point calculation and 0.09 seconds per each new image.  
  
<p align="center">
  <img src="https://github.com/PruebasVisilab/limon/blob/master/img/opticalFlow.png" alt="opticalFlow" />
</p>  
  
## Demo videos  
  
[See a demo video of LK optical flow here](https://www.flickr.com/photos/132007111@N03/25531774040/in/album-72157663571622754/)
  
[See a demo video of LK optical flow (optimized) here](https://www.flickr.com/photos/132007111@N03/25812548386/in/album-72157663571622754/)

  




       