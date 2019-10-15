# Table of contents
1. Introduction
1. Acquire data and sources
1. Install FFmpeg Video Analytics plugin
1. Run samples
# 1. Introduction
This Getting Started Guide provides detailed instructions on how to start working with FFmpeg* Video Analytics plugin (FFVA plugin). The FFVA plugin contains multiple FFmpeg elements(filter/muxer) to construct various pipelines. Some elements can run inference operations (detection, classification, identification), other elements can output inference results to screen (for instance, as overlay on top of the video) and dump results to file or publish results to popular message brokers (Kafka* ).
Consider a simple FFmpeg pipeline: