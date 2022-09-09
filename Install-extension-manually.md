You can build actual version of extension or download some of the old pre builded releases.
Currently both versions - manifest v2 & v3 bit tested and working. v3 is more actual now because v2 will be shutdown by Chrome in 2023

## Build from source code
 
1. [Download KellyC Image Downloader](https://github.com/NC22/KellyC-Image-Downloader/archive/refs/heads/master.zip) source code<br>
2. Unpack archive & Go to **extension** folder and rename manifest.v2 or v3 file to **manifest.json**<br>
2.1 For v3 go to **_build** folder and execute merge.bg.v3.bat or merge listed in bat file files manualy to background.js file
3. Exclude additional libs (extended support for joyreactor site) strings ([list of strings](https://github.com/NC22/KellyC-Image-Downloader/tree/master/_build)) from **manifest.json** if not needed or [download additional libs](https://github.com/NC22/KellyC-Image-Downloader/archive/refs/heads/master.zip) and unpack to same folder<br>

## Pre-builded versions of extension

1. <a href="https://disk.yandex.com/d/OlUjIznH1qRwhw">Download from archive</a> or from <a href="https://github.com/NC22/KellyC-Image-Downloader/releases/">releases</a> zip file with extension build
2. Unpack archive to folder

## Install

4. Install unpacked extension in developer mode for <b>Chrome</b> (any Chromium based - Opera, Edge, KiWi etc. is similar)<br>
4.1 Go to **chrome://extensions**<br>
4.2 Enable **Developer Mode** by clicking the toggle switch<br>
4.3 Click the **Load unpacked** button and select **extension** folder (folder with **manifest.json** file)<br>

