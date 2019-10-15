# Table of contents
1. [Introduction](https://github.com/VCDP/FFmpeg-patch/wiki/Getting-Started-Guide-%5Bv0.3-2019%5D#1-introduction)
1. Acquire data and sources
1. Install FFmpeg Video Analytics plugin
1. Run samples
# 1. Introduction
This Getting Started Guide provides detailed instructions on how to start working with FFmpeg* Video Analytics plugin (FFVA plugin). The FFVA plugin contains multiple FFmpeg elements(filter/muxer) to construct various pipelines. Some elements can run inference operations (detection, classification, identification), other elements can output inference results to screen (for instance, as overlay on top of the video) and dump results to file or publish results to popular message brokers (Kafka* ).  
Consider a simple FFmpeg pipeline:  
```sh
ffmpeg -i test.mp4 -vf detect=model=face-detection-adas-0001.xml:model_proc=face-detection-adas-0001.json,classify=model=emotions-recognition-retail-0003.xml:model_proc=emotions-recognition-retail-0003.json -an -f null -
```
This pipeline contains typical usage of ffmpeg command line: `-i test.mp4` specifies the input source location and a software decoder will be created implicitly for decoding. `-vf` indicates the following section contains one or more filters to do raw data post processing.
*  FFVA filter `detect` uses provided `model` to perform detection on each frame of the video file `test.mp4`. `detect` generates regions of interest (ROIs) - a list of regions where detection happened. These ROIs are used by the the next filter in the pipeline - `classify`. 
*  FFVA filter `classify` uses provided `model` and `model-proc` to classify on each ROIs on video frame. `model-proc` is a json file which configures output layer name and labels list. `classify` refers to this file to interpret the results correctly. 


