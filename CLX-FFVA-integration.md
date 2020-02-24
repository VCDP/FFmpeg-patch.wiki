# Guide to integrate FFVA v0.4.2 on Intel CLX
* This is a practical guide to build FFmpeg Video Analytics on Intel CLX server:

## 1. Clone the dockerfile which supports CLX
```sh
cd /home/mount/
git clone https://github.com/VCDP/FFmpeg-patch.git
cd FFmpeg-patch/docker
git checkout -b v0.4.2 v0.4.2
./build_docker_image.sh
```
## 2. Download related files and check related files in the right folder
### 2.1 Download open_model_zoo:
```sh
cd /home/mount/
git clone https://github.com/opencv/open_model_zoo.git
cd open_model_zoo
git checkout -b 2020.1 2020.1
```
### 2.2 Download the model files what you need. Eg.
```sh
cd /home/mount/
open_model_zoo/tools/downloader/downloader.py --name  face-detection-adas-0001
open_model_zoo/tools/downloader/downloader.py --name  face-reidentification-retail-0095
open_model_zoo/tools/downloader/downloader.py --name  vehicle-detection-adas-0002
open_model_zoo/tools/downloader/downloader.py --name  vehicle-attributes-recognition-barrier-0039
open_model_zoo/tools/downloader/downloader.py --name  vehicle-license-plate-detection-barrier-0106
open_model_zoo/tools/downloader/downloader.py --name  license-plate-recognition-barrier-0001
mv intel dldt_models_2020_1 //due to open model zoo is downloaded into /home/mount/intel, we change the folder name from “intel” to “dldt_models_2020_1”.
```
* Note:  
About the download method of the model "mobilenet-ssd", please refer to the “Example 2”. Run object detection with mobilenet-ssd model" information in the below link:  
[Getting Started Guide [v0.4 2020]](https://github.com/VCDP/FFmpeg-patch/wiki/Getting-Started-Guide-%5Bv0.4-2020%5D)
### 2.3 copy streams to /home/mount/iss_stream/
### 2.4 check model_proc files in the folder:
```sh
/home/mount/FFmpeg-patch/samples/model_proc
```
### 2.5 check gallery file in the folder:
```sh
/home/mount/FFmpeg-patch/samples/shell/reidentification/gallery/gallery.json
```
## 3. Run Docker image
```sh
cd /home/mount/FFmpeg-patch/docker
./run_docker_container.sh --models-path=/home/mount
```
## 4. Run ffmpeg pipelines(only ffmpeg pipeline samples listed here and not for benchmark test cases design).
* note 1: If iemetadata is not needed, please use "-f iemetadata /dev/null" in the ffmpeg command line.
* note 2: If trace is needed, please add "-loglevel  trace -flags unaligned" in the ffmpeg command line.

## 5. Test ffmpeg Analytic pipelines
### 5.1 Run ffmpeg pipeline to do Object Detection
```sh
ffmpeg -threads 64 -profiling_all -i /root/models/iss_stream/20_person-bicycle-car-detection_1920x1080.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/mobilenet-ssd/FP32/mobilenet-ssd.xml:model_proc=/root/models/ffmpeg/samples/model_proc/mobilenet-ssd.json:device=CPU:configs=CPU_THROUGHPUT_STREAMS=48|CPU_THREADS_NUM=48|CPU_BIND_THREAD=NO:nireq=96:batch_size=1:threshold=0.5:async_preproc=1:interval=1" -y -f null -
```
### 5.2 Run ffmpeg pipeline to do Face Detection and Recognition
```sh
ffmpeg -threads 64 -profiling_all -i /root/models/iss_stream/10_face_demographics-walking.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/face-detection-adas-0001/FP32/face-detection-adas-0001.xml:device=CPU:configs=CPU_THROUGHPUT_STREAMS=48|CPU_THREADS_NUM=48|CPU_BIND_THREAD=NO:nireq=96:batch_size=1:threshold=0.5:async_preproc=1:interval=1,classify=model=/root/models/dldt_models_2020_1/face-reidentification-retail-0095/FP32/face-reidentification-retail-0095.xml:model_proc=/root/models/ffmpeg/samples/model_proc/face-reidentification-retail-0095.json:device=CPU:configs=CPU_THROUGHPUT_STREAMS=48|CPU_THREADS_NUM=48|CPU_BIND_THREAD=NO:nireq=96:batch_size=1:threshold=0.5:async_preproc=1:interval=1" -y -f null –
```
### 5.3 Run ffmpeg pipeline to do Car Detection and Classification
```sh
ffmpeg -threads 64 -profiling_all -i /root/models/iss_stream/10_car-detection_1920x1080.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/vehicle-detection-adas-0002/FP32/vehicle-detection-adas-0002.xml:model_proc=/root/models/ffmpeg/samples/model_proc/vehicle-detection-adas-0002.json:device=CPU:configs=CPU_THROUGHPUT_STREAMS=48|CPU_THREADS_NUM=48|CPU_BIND_THREAD=NO:nireq=96:batch_size=1:threshold=0.5:async_preproc=1:interval=1,classify=model=/root/models/dldt_models_2020_1/vehicle-attributes-recognition-barrier-0039/FP32/vehicle-attributes-recognition-barrier-0039.xml:model_proc=/root/models/ffmpeg/samples/model_proc/vehicle-attributes-recognition-barrier-0039.json:device=CPU:configs=CPU_THROUGHPUT_STREAMS=48|CPU_THREADS_NUM=48|CPU_BIND_THREAD=NO:nireq=96:batch_size=1:threshold=0.5:async_preproc=1:interval=1" -y -f null -
```
### 5.4 Run ffmpeg pipeline to do Car Detection and LPR
```sh
ffmpeg -threads 64 -profiling_all -i /root/models/iss_stream/10_ccpd_selected_images_1920x1080.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/vehicle-license-plate-detection-barrier-0106/FP32/vehicle-license-plate-detection-barrier-0106.xml:model_proc=/root/models/ffmpeg/samples/model_proc/vehicle-license-plate-detection-barrier-0106.json:device=CPU:configs=CPU_THROUGHPUT_STREAMS=48|CPU_THREADS_NUM=48|CPU_BIND_THREAD=NO:nireq=96:batch_size=1:threshold=0.5:async_preproc=1:interval=1,classify=model=/root/models/dldt_models_2020_1/license-plate-recognition-barrier-0001/FP32/license-plate-recognition-barrier-0001.xml:model_proc=/root/models/ffmpeg/samples/model_proc/license-plate-recognition-barrier-0001.json:device=CPU:configs=CPU_THROUGHPUT_STREAMS=48|CPU_THREADS_NUM=48|CPU_BIND_THREAD=NO:nireq=96:batch_size=1:threshold=0.5:async_preproc=1:interval=1" -y -f null -
```
## 6. Performance tuning reference
### 6.1 Car Detection and Classification INT8
* best parameter:

 | density | threads | throughput_stream | threads_num | d_nireq | c_nireq | batch | fps |
 | --- | --- | --- | --- | --- | --- | --- | --- |
 | 42	| 1	| 8	| 1	| 2	| 1	| 1	| 30 |

* Command line:
```sh
ffmpeg -vsync 0 -threads 1 -profiling_all -i /root/models/iss_stream/2min_car-detection_1920x1080.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/vehicle-detection-adas-0002/INT8/vehicle-detection-adas-0002.xml:model_proc=/root/models/ffmpeg/samples/model_proc/vehicle-detection-adas-0002.json:device=CPU:nireq=2:threshold=0.5:interval=1:batch_size=1:async_preproc=1:configs=CPU_THROUGHPUT_STREAMS=8|CPU_THREADS_NUM=1|CPU_BIND_THREAD=NO,classify=model=/root/models/dldt_models_2020_1/vehicle-attributes-recognition-barrier-0039/INT8/vehicle-attributes-recognition-barrier-0039.xml:model_proc=/root/models/ffmpeg/samples/model_proc/vehicle-attributes-recognition-barrier-0039.json:device=CPU:nireq=1:threshold=0.5:interval=1:batch_size=1:async_preproc=1:configs=CPU_THROUGHPUT_STREAMS=8|CPU_THREADS_NUM=1|CPU_BIND_THREAD=NO" -y -f null  -
```

### 6.2 Car Detection and Classification FP32
* best parameter:						

 | density | threads | throughput_stream | threads_num | d_nireq | c_nireq | batch | fps |
 | --- | --- | --- | --- | --- | --- | --- | --- |
 | 23 |	1 |	4 |	1 | 7 |	1 |	1 |	30 |

* Command line:
```sh
ffmpeg -vsync 0 -threads 1 -profiling_all -i /root/models/iss_stream/2min_car-detection_1920x1080.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/vehicle-detection-adas-0002/FP32/vehicle-detection-adas-0002.xml:model_proc=/root/models/ffmpeg/samples/model_proc/vehicle-detection-adas-0002.json:device=CPU:configs=CPU_THROUGHPUT_STREAMS=4|CPU_THREADS_NUM=1|CPU_BIND_THREAD=NO:nireq=7:batch_size=1:threshold=0.5:async_preproc=1:interval=1,classify=model=/root/models/dldt_models_2020_1/vehicle-attributes-recognition-barrier-0039/FP32/vehicle-attributes-recognition-barrier-0039.xml:model_proc=/root/models/ffmpeg/samples/model_proc/vehicle-attributes-recognition-barrier-0039.json:device=CPU:configs=CPU_THROUGHPUT_STREAMS=4|CPU_THREADS_NUM=1|CPU_BIND_THREAD=NO:nireq=1:batch_size=1:threshold=0.5:async_preproc=1:interval=1"  -y -f null -
```

### 6.3 Object Detection INT8
* best parameter:

 | density | threads | throughput_stream | threads_num | d_nireq | batch | fps |
 | --- | --- | --- | --- | --- | --- | --- | --- |
 | 94 |	1 |	2 |	1 |	1 |	1 |	30

* Command line:
```sh
ffmpeg -vsync 0 -threads 1 -profiling_all -i  /root/models/iss_stream/2min_person-bicycle-car-detection_1920x1080.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/mobilenet-ssd/FP32_INT8/mobilenet-ssd.xml:model_proc=/root/models/ffmpeg/samples/model_proc/mobilenet-ssd.json:device=CPU:nireq=1:threshold=0.5:interval=1:batch_size=1:async_preproc=1:configs=CPU_THROUGHPUT_STREAMS=2|CPU_THREADS_NUM=1|CPU_BIND_THREAD=NO" -f null  -
```

### 6.4 Object Detection FP32
* best parameter:

 | density | threads | throughput_stream | threads_num | d_nireq | batch | fps |
 | --- | --- | --- | --- | --- | --- | --- | --- |
 | 34 |	1 |	2 |	1 |	2 |	1 |	30
 
* Command line:
```sh
ffmpeg -vsync 0 -threads 1 -profiling_all -i  /root/models/iss_stream/2min_person-bicycle-car-detection_1920x1080.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/mobilenet-ssd/FP32/mobilenet-ssd.xml:model_proc=/root/models/ffmpeg/samples/model_proc/mobilenet-ssd.json:device=CPU:nireq=2:threshold=0.5:interval=1:batch_size=1:async_preproc=1:configs=CPU_THROUGHPUT_STREAMS=2|CPU_THREADS_NUM=1|CPU_BIND_THREAD=NO" -f null  -
```

### 6.5 Face Detection and Recognition FP32
* best parameter:

 | density | threads | throughput_stream | threads_num | d_nireq | batch | fps |
 | --- | --- | --- | --- | --- | --- | --- | --- |
 | 19 |	1 |	4 |	2 |	5 |	3 |	1 |	30

* Command line:
 ```sh
ffmpeg -vsync 0 -threads 1 -profiling_all -i  /root/models/iss_stream/2min_face-demographics-walking.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/face-detection-adas-0001/FP32/face-detection-adas-0001.xml:model_proc=/root/models/ffmpeg/samples/model_proc/face-detection-adas-0001.json:device=CPU:nireq=5:threshold=0.5:interval=1:batch_size=1:async_preproc=1:configs=CPU_THROUGHPUT_STREAMS=4|CPU_THREADS_NUM=2|CPU_BIND_THREAD=NO,classify=model=/root/models/dldt_models_2020_1/face-reidentification-retail-0095/FP32/face-reidentification-retail-0095.xml:model_proc=/root/models/ffmpeg/samples/model_proc/face-reidentification-retail-0095.json:device=CPU:nireq=3:threshold=0.5:interval=1:batch_size=1:async_preproc=1:configs=CPU_THROUGHPUT_STREAMS=4|CPU_THREADS_NUM=2|CPU_BIND_THREAD=NO" -f null  -
```

### 6.6 Face Detection and Recognition INT8
* best parameter:

 | density | threads | throughput_stream | threads_num | d_nireq | c_nireq | batch | fps |
 | --- | --- | --- | --- | --- | --- | --- | --- |
 | 42 |	1 |	3 |	3 |	5 |	3 |	1 |	30

* Command line:
```sh
ffmpeg -vsync 0 -threads 1 -profiling_all -i  /root/models/iss_stream/2min_face-demographics-walking.mp4 -vf "detect=model=/root/models/dldt_models_2020_1/face-detection-adas-0001/FP32-INT8/face-detection-adas-0001.xml:model_proc=/root/models/ffmpeg/samples/model_proc/face-detection-adas-0001.json:device=CPU:nireq=5:threshold=0.5:interval=1:batch_size=1:async_preproc=1:configs=CPU_THROUGHPUT_STREAMS=3|CPU_THREADS_NUM=3|CPU_BIND_THREAD=NO ,classify=model=/root/models/dldt_models_2020_1/face-reidentification-retail-0095/FP32-INT8/face-reidentification-retail-0095.xml:model_proc=/root/models/ffmpeg/samples/model_proc/face-reidentification-retail-0095.json:device=CPU:nireq=3:threshold=0.5:interval=1:batch_size=1:async_preproc=1:configs=CPU_THROUGHPUT_STREAMS=3|CPU_THREADS_NUM=3|CPU_BIND_THREAD=NO" -f null  -
```

## 7. Other Intel official optimized models for reference to design ffmpeg pipelines
https://software.intel.com/en-us/openvino-toolkit/documentation/pretrained-models
https://github.com/opencv/open_model_zoo/tree/master/models

## 8. The following models have been verified in FFmpeg
Supported models (TBD)
