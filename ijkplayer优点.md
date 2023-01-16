参考：https://github.com/bilibili/ijkplayer

     https://blog.csdn.net/zhijiandedaima/article/details/119734586

     https://www.infoq.cn/article/g95ntgvmwq1ktmlhyqtr

## 一、介绍

ijkplayer 是Bilibili公司开源的播放器实现，整合了FFMpeg, ExoPlayer, MediaPlayer等多种实现，提供了类似于MediaPlayer的API，

可以实现软硬解码自由切换，自定义TextureView实现，同时得益于FFMpeg的能力，也能支持多种流媒体协议（RTSP，RTMP，HLS等），多种

视频编码格式（h264, mpeg4, mjpeg)，具有很高的灵活性，可以定制实现自己特色的播放器（比如支持视频缩放，视频翻转等）

## 二、优点

1、基于ffmpeg开发，支持大部分流媒体格式和编码格式。

流媒体：RTSP，RTMP，HLS等：编码格式：h264, mpeg4, mjpeg 

需要更多格式支持可以自己下载源码在Ubuntu中编译。

2、支持Android和iOS平台

3、支持软、硬编解码，支持倍速播放

### 三、与Exoplayer的对比

https://github.com/google/ExoPlayer

1、Exoplayer只支持硬码，支持的编码格式：H264格式，流媒体协议也比较常规（比如HTTP，HLS、SmoothStreaming）

2、Exoplayergoogle开发的，只支持Android。

