The standout feature of this library is its ability to schedule downloads. It is also one of its simplest. 

The first thing you'll need a `MozillaDownloader.class` object. The library gives access to such an object by:

```java
MozillaDownloader downloader = MozillaDownloader.getDownloader(getApplicationContext());
```

Using the `downloader` object above, you can now schedule a download.
I've used the Builder pattern for constructing `MozillaDownload` objects. 

```java
Calendar calendar = Calendar.getInstance();
MozillaDownloadBuilder builder = new MozillaDownloadBuilder()
        .setUrl("https://www.github.com")
download = builder.createMozillaDownload();
```

By default, the download will be scheduled for the first minute of 2000 (causing it to be scheduled immediately). This is obviously configurable.

When you call `downloader.scheduleDownload(download)`, the library makes a call to `AlarmManager` to set an alarm for the scheduled time of the download and then let `DownloadService.java` take over things from there. 

> Please note that `DownloadService.java` is an [IntentService](https://developer.android.com/reference/android/app/IntentService). If you schedule two downloads in quick succession, the `AlarmManager` will fire an alarm, but `DownloadService` will only begin the second download when the first is over because of its queuing nature. 

It's important to note that I've chosen to use `FileChannel` from the `java.nio` package for saving the file to disk. I found out from [this Oracle doc](https://docs.oracle.com/javase/7/docs/api/java/nio/channels/FileChannel.html) that this allows for OS optimizations to help saving faster, but I'd love to know if I have the wrong idea or if there's a better approach. 