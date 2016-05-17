I have been working hard on Privacy Badger the last couple of weeks and I have fixed a lot of bugs and made a lot of improvements to the speed and stability. If you were using privacy badger before but disabled it, please try it again! As of today I have only deployed it to 10% of users (it has some huge changes!) but if you want to try it out early you can take the following steps.
1. Download the crx file from the [chrome web store](https://clients2.googleusercontent.com/crx/blobs/QgAAAC6zw0qH2DJtnXe8Z7rUJP1rX98iOE5SwxVXgdVTMTKqobiCFyOuS_jNFoVMdRhW-bEA7QhvVJw2hrKrZS8b8ThMYsv0t-wxxLr4D-Sm2ZC1AMZSmuW2zjq5MsW529CVI2Rtq2QO7xWEQg/pkehgijcmpdhfbdbbnkijodmdjhbjlgp_main.crx)
2. Open a new tab to chrome://extensions
3. Drag the downloaded file and drop it onto the extensions window.
You should now have Privacy Badger version 2016.5.15

Firefox users I will have a new version out soon for you as well.

## Changelog 2015.5.16 (2.0RC1)
* Remove Adblock Plus Engine
* Switch to using storage.js and chrome storage API
* Massive refactoring of code
* Huge speed improvements
* Fixes bug where privacy badger "forgets" settings
* Fixes first run tab opening on every startup
* Fix waiting for privacy badger bug
* Fix high CPU usage bug
* Uses separate data store for incognito mode
* Ads selenium test to run pbtest.org sweet
* Fixes weird subdomain handling edge case
* Fixes bug where pages stop loading sometimes
