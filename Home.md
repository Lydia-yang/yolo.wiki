# 1. Set Yolo in Windows on CPU
## 1. Install MinGW
### a) Download and install MinGW through [the link](https://sourceforge.net/projects/mingw-w64/files/)
### b) Go to the installation path, under the path C:\MinGW\bin, rename mingw32-make.exe to make.exe.
## 2. Compile Yolo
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
## Download [model weights](https://link.zhihu.com/?target=https%3A//pjreddie.com/media/files/yolov3-tiny.weights), and run the command `.\darknet detect cfg/yolov3-tiny.cfg yolov3-tiny.weights data/dog.jpg` to get the result image predictions.jpg. Tried data/dog.jpg, data/eagle.jpg, data/giraffe.jpg, data/horses.jpg and data/kite.jpg, the reulsts and images are here:
### data/dog.jpg
### data/eagle.jpg
### data/giraffe.jpg
### data/horses.jpg
### data/kite.jpg
# 3. Run on Pascal VOC



