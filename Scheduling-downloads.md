The standout feature of this library is its ability to schedule downloads. It is also one of its simplest. 

The first thing you're going to need to before doing anything with this library is getting a `MozillaDownloader.class` object. The library gives access to such an object by:

```java
MozillaDownloader downloader = MozillaDownloader.getDownloader(Context context);
```

Using the `downloader` object above, you can now schedule a download.
I've used the Builder pattern for constructing `MozillaDownload` objects. 

```java
Calendar calendar = Calendar.getInstance();
calendar.set(2000, 0, 0);
MozillaDownloadBuilder builder = new MozillaDownloadBuilder()
        .setUrl("https://www.github.com")
        .setScheduledTime(calendar.getTime());
download = builder.createMozillaDownload();
```

Note that the time set for the download above will cause the download to start immediately, since it is already way past 2000. 

When you call `downloader.scheduleDownload(download)`, the library makes a call to `AlarmManager` to set an alarm for the scheduled time of the download and then let `DownloadService.java` take over things from there. 

> Please note that `DownloadService.java` is an `IntentService`. If you schedule two downloads in quick succession, the `AlarmManager` will fire an alarm, but `DownloadService` will only begin the second download when the first is over because of its queuing nature. 

It's important to note that I've chosen to use `FileChannel` from the `java.nio` package for saving the file to disk. I found out from [this Oracle doc](https://docs.oracle.com/javase/7/docs/api/java/nio/channels/FileChannel.html) that this allows for OS optimizations to help saving faster, but I'd love to know if I have the wrong idea or if there's a better approach. 