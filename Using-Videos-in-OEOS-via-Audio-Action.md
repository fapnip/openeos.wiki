The EOS editor on milovana.com only supports uploading JPEG images and MP3 files.   

To use short (up to 60 second) videos, you'll need to upload them to https://www.redgifs.com or https://gfycat.com.

Because EOS has no native support for videos, OEOS allows you to hack them in to an EOS Audio Action's locator string, or link to them directly in script using [`new Video(...)`](Video)

**To create a link to a video:**

1. Upload a simple placeholder.mp3 to EOS' file area. Can be a sound of anything and named anything.

2. Now, add an Audio action to your tease and select that placeholder.mp3 file.

3. [URL encode](https://meyerweb.com/eric/tools/dencoder/) the direct link to your redgifs.com or gfycat.com video.   

   For example:

   `https://thumbs.gfycat.com/OldThirstyAmericancicada-mobile.mp4`

   Becomes:

   `https%3A%2F%2Fthumbs.gfycat.com%2FOldThirstyAmericancicada-mobile.mp4`

   _Note:  The URL must be a direct link to the video, not a page that hosts the video._

4. Append that link to the file:placeholder.mp3 locator in your Audio action, along with some special sauce.

   The locator should now look like:

   `file:placeholder.mp3+(|oeos-video:https%3A%2F%2Fthumbs.gfycat.com%2FOldThirstyAmericancicada-mobile.mp4)`

   Note that the URL encoded link is wrapped by `+(|oeos-video:` and `)`

If you'd like to create a list of video links that OEOS will randomly select from, you need to put the links in a JSON array, then URL encode that.

For example:

`["https://thumbs.gfycat.com/OldThirstyAmericancicada-mobile.mp4","https://thumbs.gfycat.com/BossyShockingIncatern-mobile.mp4"]`

Would become:

`%5B%22https%3A%2F%2Fthumbs.gfycat.com%2FOldThirstyAmericancicada-mobile.mp4%22%2C%22https%3A%2F%2Fthumbs.gfycat.com%2FBossyShockingIncatern-mobile.mp4%22%5D`

And then finally:

`file:placeholder.mp3+(|oeos-video:%5B%22https%3A%2F%2Fthumbs.gfycat.com%2FOldThirstyAmericancicada-mobile.mp4%22%2C%22https%3A%2F%2Fthumbs.gfycat.com%2FBossyShockingIncatern-mobile.mp4%22%5D)`


**Note:**  If using an `oeos-video` in an EOS audio action, the audio action's `"Continue across pages"` switch takes on a different meaning in OEOS.  If on, the video will play asynchronously, moving on to the next action as soon as the video starts.  If off, the video will display synchronously, moving on to the next action after the video completes.

**Issues:**  Pages that contain the oeos-video hack should not be linked to directly via GOTO action from the start page, or from any page that you would like to keep compatible with the standard EOS player.  EOS' preloader seems to choke on audio locators with extended matching.  Use pages.goto(...) in an eval instead to keep the preloader from following.  (The OEOS pro-loader will pre-buffer **all** audio and "video" actions at the start of the tease.)