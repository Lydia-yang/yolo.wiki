# 1. Set Yolo in Windows on CPU
## 1) Install MinGW
### a) Download and install MinGW through [the link](https://sourceforge.net/projects/mingw-w64/files/)
### b) Go to the installation path, under the path C:\MinGW\bin, rename mingw32-make.exe to make.exe.
## 2) Compile Yolo
### a) Download [the yolo code](https://github.com/pjreddie/darknet)
### b) Change the code
* For Makefile, delet go.o to get `EXECOBJA=captcha.o lsd.o super.o art.o tag.o cifar.o rnn.o segmenter.o regressor.o classifier.o coco.o yolo.o detector.o nightmare.o darknet.o`.
* For examples/darknet.c, annotate the code `//extern void run_go(int argc, char **argv);` and `//run_go(argc, argv);`.
* For include/darknet.h, add the code `#include<time.h>` to the head.
### c) Compile
* Run terminal (mingw-w64.bat) in MinGW-W64 project, change the directory to the yolo directory and run make command to compile.
* After finishing compile, you can see the generated file darknet.exe in your yolo directory.
* Copy libwinpthread-1.dll under the path C:\MinGW\bin to the root of your yolo directory.
# 2. Run for 5 Individual Images
## Download [model weights](https://pjreddie.com/media/files/yolov3-tiny.weights), and run the command `.\darknet detect cfg/yolov3-tiny.cfg yolov3-tiny.weights data/dog.jpg` to get the result image predictions.jpg. Tried data/dog.jpg, data/eagle.jpg, data/giraffe.jpg, data/horses.jpg and data/kite.jpg, the reulsts and images are here:
### data/dog.jpg
![](https://github.com/Lydia-yang/yolo/blob/master/results/dog-pre.jpg)
![](https://github.com/Lydia-yang/yolo/blob/master/results/dog-cmd.PNG)
### data/eagle.jpg
![](https://github.com/Lydia-yang/yolo/blob/master/results/eagle-pre.jpg)
![](https://github.com/Lydia-yang/yolo/blob/master/results/eagle-pre.PNG)
### data/giraffe.jpg
![](https://github.com/Lydia-yang/yolo/blob/master/results/giraffe.jpg)
![](https://github.com/Lydia-yang/yolo/blob/master/results/giraffe.PNG)
### data/horses.jpg
![](https://github.com/Lydia-yang/yolo/blob/master/results/horses.jpg)
![](https://github.com/Lydia-yang/yolo/blob/master/results/horses.PNG)
### data/kite.jpg
![](https://github.com/Lydia-yang/yolo/blob/master/results/kite.jpg)
![](https://github.com/Lydia-yang/yolo/blob/master/results/kite.PNG)
# 3. Run on Pascal VOC
## 1) Download the dataset, used [VOC2006](http://host.robots.ox.ac.uk/pascal/VOC/databases.html#VOC2006) here.
## 2) Process data
* Use 5 types of images in VOC2006: 'bicycle', 'bus', 'car', 'dog', 'cat'. There are 40 images for each type, 200 images in total.
* To generate the list, use yolo/data/generate_test.py to generate the file voc.2006.test. Need to config the data path `path = 'VOCdevkit/VOC2006/ImageSets' pathimg = 'VOCdevkit/VOC2006/PNGImages/'`
## 3) Get the results
* First, need to config the path in yolo/python/darknet.py `lib = CDLL("yolo/libdarknet.so", RTLD_GLOBAL)`. 
* Then run yolo/python/detector.py to get the confusion matrix, need to config `dataset = 'VOC2006'`. For different model, config `model_type = 'tiny'` or `model_type = 'small'`.
### a) Results for tiny model (Yolov3)
The accuracy is 0.425, and confusion matrix is below:
![](https://github.com/Lydia-yang/yolo/blob/master/results/voc_tiny_cm.PNG)
![](https://github.com/Lydia-yang/yolo/blob/master/results/VOC2006_tiny_model.png)
### b) Results for samll model (Yolov2)
The accuracy is 0.53, and confusion matrix is below:
![](https://github.com/Lydia-yang/yolo/blob/master/results/VOC2006_yolov2.PNG)
![](https://github.com/Lydia-yang/yolo/blob/master/results/VOC2006_yolov2_model.png)
# 4. Run on AWA2
## 1) Download the dataset [AWA2](http://cvml.ist.ac.at/AwA2/AwA2-data.zip).
## 2) Process data
* Use 5 types of images in AWA2: 'horse', 'sheep', 'giraffe', 'elephant', 'cow'. There are 40 images for each type, 200 images in total.
* To generate the list, use yolo/data/generate_test.py to generate the file awa2.test. Need to config the data path `path = 'Animals_with_Attributes2\JPEGImages'`
## 3) Get the results
* First, need to config the path in yolo/python/darknet.py `lib = CDLL("yolo/libdarknet.so", RTLD_GLOBAL)`. 
* Then run yolo/python/detector.py to get the confusion matrix, need to config `dataset = 'AWA2'`. For different model, config `model_type = 'tiny'` or `model_type = 'small'`.
### a) Results for tiny model (Yolov3)
The accuracy is 0.72, and confusion matrix is below:  
![](https://github.com/Lydia-yang/yolo/blob/master/results/awa2_tiny_cm.PNG)
![](https://github.com/Lydia-yang/yolo/blob/master/results/AWA2_tiny.png)
### b) Results for samll model (Yolov2)
The accuracy is 0.91, and confusion matrix is below:  
![](https://github.com/Lydia-yang/yolo/blob/master/results/AWA2-yolov2-cm.PNG)
![](https://github.com/Lydia-yang/yolo/blob/master/results/AWA2_yolov2.png)
# 5. Analysis 
Yolo frame object detection as a single regression problem, straight from image pixels to bounding box coordinates and class probabilities. It will resize the input image to 448X448, and then send to CNN network to obtain the detected target. Specifically, the input image will be divided into SxS grid, and each grid cell is responsible for detecting the targets whose center point falls in the grid. Each grid cell predicts B bounding boxes and confidence scores for those boxes, also C conditional class probalities to get the final prediction tensor. The YOLO design enables end-to-end training and realtime speeds while maintaining high average precision.
  
From the results, we can see that, for a single image, Yolo can get the prediction results quickly, which can be used for realtime system, and it also can predict different objects with probability and bounding box. When test on VOC2006 and AWA2 datasets, Yolo not perform well, the top1 accuracies are not so good, which means it can not have a high percision on the classification task of images although it is fast. Compared the performance on VOC2006, Yolo get higher accuracy on AWA2, possibly because images in AWA2 have higher resolution to provide more information, aslo with less other interference objects. In addition, Yolov2 performs better than Yolov3, since Yolov3 is designed for multi-label classification and small object detection compared to Yolov2, may not suitable for one single classification.



