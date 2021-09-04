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
### data/eagle.jpg
### data/giraffe.jpg
### data/horses.jpg
### data/kite.jpg
# 3. Run on Pascal VOC
## 1) Download the dataset, used [VOC2006](http://host.robots.ox.ac.uk/pascal/VOC/databases.html#VOC2006) here.
## 2) Process data
* Use 5 types of images in VOC2006: 'bicycle', 'bus', 'car', 'dog', 'cat'. There are 40 images for each type, 200 images in total.
* To generate the list, use yolo/data/generate_test.py to generate the file voc.2006.test. Need to config the data path `path = 'VOCdevkit/VOC2006/ImageSets' pathimg = 'VOCdevkit/VOC2006/PNGImages/'`
## 3) Get the results
* First, need to config the path in yolo/python/darknet.py `lib = CDLL("yolo/libdarknet.so", RTLD_GLOBAL)`. 
* Then run yolo/python/detector.py to get the confusion matrix. For different model, just change the variable.
### a) Confusion matrix for tiny model
### b) Confusion matrix for samll model
# 4. Run on AWA2
## 1) Download the dataset [AWA2](http://cvml.ist.ac.at/AwA2/AwA2-data.zip).
## 2) Process data
* Use 5 types of images in AWA2:     . There are 40 images for each type, 200 images in total.
* To generate the list, use yolo/data/generate_test.py to generate the file voc.2006.test. Need to config the data path `path = 'VOCdevkit/VOC2006/ImageSets' pathimg = 'VOCdevkit/VOC2006/PNGImages/'`
## 3) Get the results
* First, need to config the path in yolo/python/darknet.py `lib = CDLL("yolo/libdarknet.so", RTLD_GLOBAL)`. 
* Then run yolo/python/detector.py to get the confusion matrix. For different model, just change the variable.
### a) Confusion matrix for tiny model
### b) Confusion matrix for samll model
# 5. Analysis



