# Tích hợp quay phát (Livestream)

#### Thêm thư viện vào project

Copy *sigma-live.aar* vào thư mục app/libs, sau đó thêm vào dependencies:

```xml
implementation fileTree(dir: 'libs', include: ["*.aar"])
```

#### Tích hợp module Livestream

Khai báo permissions trong *AndroidManifiest.xml*

```xml
+ Manifest.permission.RECORD_AUDIO
+ Manifest.permission.CAMERA
```
> Kể từ *Android 6.0 (API level 23)* việc xin quyền RECORD_AUDIO và CAMERA cần thông qua *requestPermissions*, nhằm hiển thị giao diện để người dùng chấp nhận quyền truy cập cho ứng dụng

```java
ActivityCompat.requestPermissions(MainActivity.this,
    new String[]{Manifest.permission.CAMERA, Manifest.permission.RECORD_AUDIO}, REQUEST_CODE);
```
```java
@Override
public void onRequestPermissionsResult(int requestCode,
                                       String permissions[], int[] grantResults) {
    switch (requestCode) {
        case REQUEST_CODE: {
            // If request is cancelled, the result arrays are empty.
            if (grantResults.length > 0
                && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                // permission was granted, yay! Do the
                // contacts-related task you need to do.
            } else {
                // permission denied, boo! Disable the
                // functionality that depends on this permission.
            }
            return;
        }
    }
}
```

Khởi tạo công cụ LiveStream

```java
mLiveManager = LiveManager.getInstance();
mLiveManager.setup(Activity.this, (ViewGroup) findViewById(R.id.cameraPreviewContainer), newLiveManager.LiveListener() {
@Override
public void onLiveStarting() {
    }
@Override
public void onLiveStarted() {
    }
@Override
public void onLiveError(Exception ex) {
    }
@Override
public void onLiveStopped() {
    }
});
```

Thiết lập độ phân giải

```java
List<LiveManager.Resolution> list = mLiveManager.getSupportedResolutions();
mLiveManager.setResolution(list.get(index));
```

Bật tắt âm thanh Livestream

```java
mLiveManager.setAudioEnable(true/false);
```

Chọn camera trước sau

```java
mLiveManager.switchCameraFace();	
mLiveManager.setCameraFace(LiveManager.CameraFace.Back);
mLiveManager.setCameraFace(LiveManager.CameraFace.Front);
```

Bật tắt luồng stream

```java
if (mLiveManager.isRunning())
mLiveManager.stop();
else 
mLiveManager.start(url);
```





# Tích hợp Player (SHLS - low latency)

Yêu cầu hệ thống

	1. Min Sdk version 14
	2. Exoplayer version 2.9.6 trở lên

Để tích hợp hệ thống SHls, vui lòng thực hiện theo các bước sau:

	1. Tích hợp ExoPlayer phiên bản 2.9.6 trở lên
 	2. Tích hợp module SHls
 	3. Khởi tạo SHlsExoPlayer
 	4. Khởi tạo SHlsMediaSource
 	5. Sử dụng player sau khi hoàn thành

#### Tích hợp ExoPlayer phiên bản 2.9.6 trở lên

SHls được tích hợp dưới dạng một module của ExoPlayer phiên bản 2.9.6 trở lên

Thêm Google và JCenter repositories vào *build.gradle*

```xml
repositories {
    google()
    jcenter()
}
```

Thêm các module *ExoPlayer*

```xml
implementation 'com.google.android.exoplayer:exoplayer:2.9.6'
implementation 'com.google.android.exoplayer:exoplayer-core:2.9.6'
implementation 'com.google.android.exoplayer:exoplayer-dash:2.9.6'
implementation 'com.google.android.exoplayer:exoplayer-ui:2.9.6'
implementation 'com.google.android.exoplayer:exoplayer-hls:2.9.6'
implementation 'com.google.android.exoplayer:exoplayer-smoothstreaming:2.9.6'
```

Bật hỗ trợ Java 8

```xml
compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
}
```

#### Tích hợp Module SHls

Copy *library-shls-release.aar* vào thư mục *app/libs*, sau đó thêm vào dependencies:

```
implementation fileTree(dir: 'libs', include: ["*.aar"])
```

Khởi tạo *SHlsExoPlayer*

```java
player = SHlsExoPlayerFactory.newSHlsInstance(
context, renderersFactory, trackSelector, drmSessionManager, bufferLength);
```

Khởi tạo *SHlsMediaSource*

```java
SHlsPlaylistCallback shlsCallback = new SHlsPlaylistCallback() {
    @Override
    public void onLiveStreamPause() {
    	// show stream discontinued, phần lớn các trường hợp sẽ gửi về trước khi player chuyển trạng thái buffer
    }

    @Override
    public void onLiveStreamResume() {
    	// reload source here
    }
};
mediaSource = SHlsMediaSourceFactory(dataSourceFactory)
            .setPlaylistParserFactory(
                new DefaultSHlsPlaylistParserFactory(shlsCallback))
            .createMediaSource(uri);
```

Khởi tạo *trackselector*

> ***SHlsTrackSelectionFactory*** có thể sử dụng mặc định để thay thế bộ đo băng thông của *exoplayer* đối với các luồng không phải **ultralow-latency**. Tuy nhiên bắt buộc sử dụng đối với các luồng **ultralow-latency**, nó đảm bảo việc tự động chuyển luồng khi chất lượng mạng biến động

``` java
SHlsTrackSelectionFactory adaptiveTrackSelectionFactory = new SHlsTrackSelectionFactory(1900);
adaptiveTrackSelectionFactory.setBufferProvider(
new SHlsTrackSelectionBufferProvider() {
    @Override
    public float getCurrent() {
        if (player != null)
        	return player.getTotalBufferedDuration() / 1000f;
        return 0;
    }

    @Override
    public float getPreferBuff() {
        if (player != null)
        	return ((SHlsExoPlayer) player).getTargetBufferTime();
        return -1f;
    }
});
trackSelector = new DefaultTrackSelector(adaptiveTrackSelectionFactory);
```



Chi tiết việc tích hợp và sử dụng ExoPlayer 2.9.6 có thể tham khảo: [Github ExoPlayer](<https://github.com/google/ExoPlayer>)



