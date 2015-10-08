## About

Dashchan - Android client for imageboards.

The client requires Android 4.0 or higher.

Dashchan doesn't support imageboards by itself. It uses apps-extensions for this purpose. The list of available extensions is available on [project home page](/Mishiranu/Dashchan).

* [Changelog](wiki/Changelog-EN)

## Contact author

* Email: [fukurou.mishiranu@gmail.com](mailto:fukurou.mishiranu@gmail.com)
* Twitter: [@dashdevelop](https://twitter.com/dashdevelop)

You can use GitHub issues system to contact with me.

## Problem solving

Contact me and describe your problem and method of it's reproducing. It's advisable to attach a log, if it possible. The following are possible cases and methods of log obtaining.

#### The app crashes

The app makes a log in **Android/data/com.mishiranu.dashchan/errors** when it crashes.

#### The app shows "Extension error" or "Unable to download data" messages

You must create **logs** directory in **Android/data/com.mishiranu.dashchan**. The logs will be saved in this directory when some failures appears. You must restart app after making a directory.

## How to use "Code, number, URL" field

#### On all pages

* `board_code` or `/board_code` — go to board threads (for example, `mobi` or `/8`)
* `board_code thread_number` — go to thread (for example, `mobi 307707`)
* `#thread_number` — go to thread on current board (for example, `#307707`)
* `URL` — go to thread by address (for example, `https://2ch.hk/mobi/res/307707.html`)

#### In threads list

* `page_number` — go to page by its number (for example, `4`)

#### In thread

* `post_index` — go to post by its ordinal index (for example, `12`)
* `post_number` — go to post by its real number (for example, `307707`)

Searching by index has a higher priority.