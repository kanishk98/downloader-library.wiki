> Limitation: Currently, the library only supports downloading one link at a time - which means that we can also pause/cancel only the currently in-progress download. 

When the library is downloading a certain file, it does so in chunks. The size of these chunks is configurable via `download.setChunkBytes(long bytes)` and is 128KB by default. So when a download is in progress, the thread running our `DownloadExecutor.java` foreground service keeps looping over the size of the file, 128KB at a time, and keeps transferring this data to our `targetPath`. 

When you pause a download, a broadcast is sent to `DownloadExecutor.java` telling the receiver to set the `volatile` instance variable `pause` to true (similarly for cancelling a download). Our downloading loop is programmed to stop when either `pause` or `cancel` (both `volatile` variables) become true. 

After stopping the download, pausing and cancellation perform different functions. Pausing a download causes it to be saved in `SharedPreferences` as JSON for resuming later. Cancellation deletes the file, if present, at the target path. 