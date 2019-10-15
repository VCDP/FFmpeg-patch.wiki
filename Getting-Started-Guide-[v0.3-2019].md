# Table of contents
1.&nbsp;&nbsp;[Introduction](#introduction)  
2.&nbsp;&nbsp;[Acquire data and sources](#acquire-data-and-sources)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.&nbsp;&nbsp;[Get FFmpeg* Video Analytics patches](#clone-ffmpeg-video-analytics-patches-repository)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2.&nbsp;&nbsp;[Download models in IR format](#download-models)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.3.&nbsp;&nbsp;[Prepare video files](#prepare-video-files)  
3.&nbsp;&nbsp;[Install FFmpeg* Video Analytics plugin](#install-FFmpeg-video-analytics-plugin)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.&nbsp;&nbsp;[Install in Docker* image](#install-in-docker-image)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.&nbsp;&nbsp;[Install on host machine](#install-on-host-machine)  
4.&nbsp;&nbsp;[Run samples](#run-samples)  
5.&nbsp;&nbsp;[Advanced usage](#advanced-usage)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.&nbsp;&nbsp;[Use Caffe* models](#use-caffe-models)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.2.&nbsp;&nbsp;[Use TensorFlow* models](#use-tensorflow-models)  
# 1. Introduction <a name="introduction"></a>
This Getting Started Guide provides detailed instructions on how to start working with FFmpeg* Video Analytics plugin (FFVA plugin). The FFVA plugin contains multiple FFmpeg elements(filter/muxer) to construct various pipelines. Some elements can run inference operations (detection, classification, identification), other elements can output inference results to screen (for instance, as overlay on top of the video) and dump results to file or publish results to popular message brokers (Kafka* ).  
Consider a simple FFmpeg pipeline:  
```sh
ffmpeg -i test.mp4 -vf detect=model=face-detection-adas-0001.xml:model_proc=face-detection-adas-0001.json,classify=model=emotions-recognition-retail-0003.xml:model_proc=emotions-recognition-retail-0003.json -an -f null -
```
This pipeline contains typical usage of ffmpeg command line: `-i test.mp4` specifies the input source location and a software decoder will be created implicitly for decoding. `-vf` indicates the following section contains one or more filters to do raw data post processing.
*  FFVA filter `detect` uses provided `model` to perform detection on each frame of the video file `test.mp4`. `detect` generates regions of interest (ROIs) - a list of regions where detection happened. These ROIs are used by the the next filter in the pipeline - `classify`. 
*  FFVA filter `classify` uses provided `model` and `model-proc` to classify on each ROIs on video frame. `model-proc` is a json file which configures output layer name and labels list. `classify` refers to this file to interpret the results correctly.  
Inorder to show the results on top of a playing video, we need to use another tool `ffplay` and the command looks like:
```sh
ffplay -i test.mp4 -vf detect=model=face-detection-adas-0001.xml:model_proc=face-detection-adas-0001.json,classify=model=emotions-recognition-retail-0003.xml:model_proc=emotions-recognition-retail-0003.json,ocv_overlay
```
*  You may have noticed that filter `ocv_overlay` is added into the filter chain, now it can only support drawing detected bounding box on top of the video.
This article is divided into the following sections:

Paragraph 2 <b>[Acquire data and sources](#acquire-data-and-sources)</b> describes what data to prepare on host machine. FFVA plugin uses OpenVINO<sup>&#8482;</sup> Toolkit's Inference Engine which uses CNN (Convolutional Neural Network) models in IR (Intermediate Representation) format. IR format includes a pair of files: .xml for describing topology and .bin containing weights. The input video files will be also required.

Paragraph 3 <b>[Install FFmpeg Video Analytics plugin](#install-ffmpeg-video-analytics-plugin)</b> describes two options to install FFVA plugin: on a Docker image or on host machine. If you choose Docker image, you can build it through [OpenVisualCloud/Dockerfiles](https://github.com/OpenVisualCloud/Dockerfiles). If you choose host machine, you will need to build FFVA plugin from source.

Paragraph 4 <b>[Run samples](#run-samples)</b> describes how to run samples. The data preparation for this section is described in section 2. For Docker image, the folders including video files and model files are mounted from host and environment variables are set; for host machine, only environment variables are set.

Paragraph 5 <b>[Advanced usage](#advanced-usage)</b> describes more FFVA plugin samples. It will show examples of how to convert the original CNN models in Caffe* and TensorFlow* into IR format by OpenVINO<sup>&#8482;</sup> Toolkit's [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_prepare_model_convert_model_Converting_Model.html). The converted models will be used by the FFVA inference filters.

# 2. Acquire data and sources <a name="acquire-data-and-sources"></a>

First, define you workspace path and create directories to store the data:
```sh
mkdir ~/ffva
mkdir ~/ffva/data
mkdir ~/ffva/data/models
mkdir ~/ffva/data/models/intel
mkdir ~/ffva/data/models/common
mkdir ~/ffva/data/video
```

## 2.1. Clone FFmpeg Video Analytics patches repository <a name="clone-ffmpeg-video-analytics-patches-repository"></a>
```sh
# Download FFVA patch repository
git clone https://github.com/VCDP/FFmpeg-patch.git ~/ffva/FFmpeg-patch
```
## 2.2. Download models in IR format <a name="download-models"></a>
Models in IR format can be downloaded by Model Downloader tool of [Open Model Zoo](https://github.com/opencv/open_model_zoo) (OMZ). IR model is the format which can be used directly by samples, please use following commands to download a set of IR models used by section 4.
```sh
# Download OMZ to have Model Downloader
git clone https://github.com/opencv/open_model_zoo.git ~/ffva/open_model_zoo

# Download models listed in intel_models_for_samples.LST into ~/ffva/data/models/intel folder
cd ~/ffva/open_model_zoo/tools/downloader
python3 downloader.py --list ~/ffva/FFmpeg-patch/media-analytics/samples/model_downloader_configs/intel_models_for_samples.LST -o ~/ffva/data/models/intel
```
The above commands will download several models in IR format which are ready to be used with FFVA filters and which are required for samples to run. 

## 2.3. Prepare video files <a name="prepare-video-files"></a>
FFVA plugin is not distributed with any video files. You can supply your own or use freely licensed content from sites like [Pexels](https://www.pexels.com/videos). Any video with cars, pedestrians, humans, human faces can be used. Refer to following commands to copy downloaded video files to `~/ffva/data/video` directory:
```sh
# uncomment below and use with appropriate videos path
# cp <path/to/downloaded/videos/folder>/* ~/ffva/data/video
```
