1. Download repository
2. Go to "extension" folder and rename one of manifest files v2-v3 (v3 is more actuall version for Chrome) to manifest.json
3. Exclude additional libs strings from manifest if not needed or download additional libs from https://github.com/NC22/KellyC-JoyReactor and unpack all files to "extension" folder

Optional libs lines that can be removed from manifest.json :

"lib/profiles/joyreactor.js", 
"lib/profiles/joyreactor.unlock.js",
"lib/profiles/topjoyreactor.js",
"lib/profiles/joyreactor.unlock.d.js",
"env/init/joyreactorFront.js", 

4. <a href="https://developer.chrome.com/docs/extensions/mv3/getstarted/#unpacked">Gaid from Chrome</a>

- Go to chrome://extensions
- Alternatively, open this page by clicking on the Extensions menu button and selecting Manage Extensions at the bottom of the menu.
- Alternatively, open this page by clicking on the Chrome menu, hovering over More Tools then selecting Extensions
- Enable Developer Mode by clicking the toggle switch next to Developer mode.
- Click the Load unpacked button and select the extension directory.

![](https://wd.imgix.net/image/BhuKGJaIeLNPW9ehns59NfwqKxF2/vOu7iPbaapkALed96rzN.png?auto=format&w=741)