1. Download repository
2. Go to **extension** folder and rename one of manifest files v2-v3 (v3 is more actuall version for Chrome) to manifest.json
3. Exclude additional libs strings from manifest if not needed or download additional libs from https://github.com/NC22/KellyC-JoyReactor and unpack all files to **extension** folder

Optional libs lines that can be removed from manifest.json :

"lib/profiles/joyreactor.js", 
"lib/profiles/joyreactor.unlock.js",
"lib/profiles/topjoyreactor.js",
"lib/profiles/joyreactor.unlock.d.js",
"env/init/joyreactorFront.js", 

4.1 Go to **chrome://extensions**
4.2 Enable **Developer Mode** by clicking the toggle switch next to Developer mode.
4.3 Click the Load unpacked button and select the **extension** folder

![](https://wd.imgix.net/image/BhuKGJaIeLNPW9ehns59NfwqKxF2/vOu7iPbaapkALed96rzN.png?auto=format&w=741)