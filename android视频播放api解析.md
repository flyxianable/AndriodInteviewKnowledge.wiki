Android原生视频播放API

# 一、VideoView 

## 1、源码

public class VideoView extends SurfaceView
        implements MediaPlayerControl{

    private SurfaceHolder mSurfaceHolder = null;

    private MediaPlayer mMediaPlayer = null;

   public VideoView(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {

        //...

        getHolder().addCallback(mSHCallback);

        getHolder().setType(SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS);

        
    }

    private void openVideo() {

          //...

          mMediaPlayer.setDataSource(mContext, mUri, mHeaders);

          mMediaPlayer.setDisplay(mSurfaceHolder);
     }

    public SurfaceHolder getHolder() {
        return mSurfaceHolder;
    }

    @Override
    public void start() {

        if (isInPlaybackState()) {

            mMediaPlayer.start();

            mCurrentState = STATE_PLAYING;
        }
    }

    SurfaceHolder.Callback mSHCallback = new SurfaceHolder.Callback(){
        public void surfaceCreated(SurfaceHolder holder){

            mSurfaceHolder = holder;

            openVideo();
       }

      public void surfaceChanged(SurfaceHolder holder, int format,
                                    int w, int h){
                //...

                start();
            
      }

  }


}


## 2、使用

【布局】

      <VideoView
        android:id="@+id/videoView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        />

【代码调用】

videoView.setVideoURI(Uri.parse("https://vfx.mtime.cn/Video/2019/02/04/mp4/190204084208765161.mp4"));
        videoView.start();


# 二、MediaPlayer + SurfaceView

## 1、 支持的视频格式

   【参考】

     https://developer.android.com/guide/topics/media/media-formats?hl=zh-cn

     https://blog.csdn.net/aaa1050070637/article/details/90407474

    • 3GPP    (.3gp )
    • MPEG-4  (.mp4 )
    • MPEG-TS (.ts )
    • WebM    (.webm )

## 2、 源码

    参考：https://juejin.cn/post/6844903813363531790
    
### （1）SurfaceView介绍
    
#### 【SurfaceView】

     视频的编码格式后，再通过编码格式进行解码，最后得到一帧一帧的图像，并把这些图像快速的显示在界面上，即为播放一段视频。

     MediaPlayer也提供了相应的方法设置SurfaceView显示图片，只需要为MediaPlayer指定SurfaceView显示图像即可。

     它的完整API如下：void setDisplay(SurfaceHolder sh);

     它需要传递一个SurfaceHolder对象，SurfaceHolder可以理解为SurfaceView装载需要显示的一帧帧图像的容器，

     它可以通过SurfaceHolder.getHolder()方法获得。

#### 【SurfaceView与View的区别】

      （1）View在主线程中对页面进行刷新，而SurfaceView则开启一个子线程来对页面进行刷新

      （2）SurfaceView它拥有独立的特殊的绘制表面，即 它不与其宿主窗口共享一个绘制表面

      （3）View在绘图时没有实现双缓冲机制，SurfaceView在底层机制中就实现了双缓冲机制。

#### 【SurfaceView双缓冲】

      SurfaceView和大部分视频应用一样，把视频流解析成一帧帧的图像进行显示。
     但是如果把这个解析的过程放到一个线程中完成，可能在上一帧图像已经显示过后，下一帧图像还没有来得及解析，这样会导致画面的不流畅或者声音和视频不同步的问题。
     所以SurfaceView和大部分视频应用一样，通过双缓冲的机制来显示帧图像。

     双缓冲可以理解为有两个线程轮番去解析视频流的帧图像，当一个线程解析完帧图像后，把图像渲染到界面中，
     同时另一线程开始解析下一帧图像，使得两个线程轮番配合去解析视频流，以达到流畅播放的效果。

![image](https://user-images.githubusercontent.com/2321886/214587406-51dda51d-193a-451a-abd3-4f2817a610e9.png)

### （2）SurfaceHolder

     SurfaceView内部实现了双缓冲的机制，但是实现这个功能是非常消耗系统内存的。
    因为移动设备的局限性，Android在设计的时候规定，SurfaceView如果为用户可见的时候，创建SurfaceView的SurfaceHolder用于显示视频流解析的帧图片，
    如果发现SurfaceView变为用户不可见的时候，则立即销毁SurfaceView的SurfaceHolder，以达到节约系统资源的目的。

### （3）MediaPlayer源码分析

     public class MediaPlayer{

         public void setSurface(Surface surface) {
           
            mSurfaceHolder = null;

            _setVideoSurface(surface);

           //...
         }

        /*
       * Update the MediaPlayer SurfaceTexture.
       * Call after setting a new display surface.
       */
       private native void _setVideoSurface(Surface surface);


       public void setDisplay(SurfaceHolder sh) {
         
         _setVideoSurface(surface);

         //...
      }

      public static MediaPlayer create(Context context, Uri uri, SurfaceHolder holder,
            AudioAttributes audioAttributes, int audioSessionId) {

          MediaPlayer mp = new MediaPlayer();
          //...
          mp.setDataSource(context, uri);

          //调用setDisplay
          if (holder != null) {
             mp.setDisplay(holder);
          }

          mp.prepare();

          return mp;
      }


  }

## 3、使用

### (1)布局
      
      <SurfaceView
        android:id="@+id/surface"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        />

### （2）代码调用

       SurfaceView surfaceView = findViewById(R.id.surface);

        SurfaceHolder surfaceHolder = surfaceView.getHolder();

        surfaceHolder.addCallback(this);

        mediaPlayer = new MediaPlayer();
        
        mediaPlayer.setDataSource(Const.url);
       
        mediaPlayer.setOnPreparedListener(new MediaPlayer.OnPreparedListener() {
            @Override
            public void onPrepared(MediaPlayer mp) {
                mp.start();
            }
        });

      @Override
      public void surfaceCreated(@NonNull SurfaceHolder holder) {
        Surface surface = holder.getSurface();
        mediaPlayer.setSurface(surface);
        mediaPlayer.prepareAsync();
        //或
        mediaPlayer.setDisplay(holder);
        mediaPlayer.prepareAsync();
        
    }

