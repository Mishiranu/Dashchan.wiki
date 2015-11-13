Non-obvious features guide.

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

## Subdirectory pattern configuration

This option is used for automatic generation of subdirectory path in case of saving files using downloading dialog.

Ordinary characters are used to specify a path excepting forbidden system's ones (they will be replaced with `_`). The following special characters are used for substituting the corresponding values:

* `\c` — Imageboard code (`dvach`, `fourchan`, ...)
* `\d` — Imageboard title (`2ch.hk`, `4chan.org`, ...)
* `\b` — Board code (`b`, `g`, ...)
* `\t` — Thread identifier (`625219`, ...)
* `\e` — Thread title (`Dashchan thread`, ...)

In case of empty thread title it replaced by OP comment. Empty values will be replaced to `null`.

You can put special characters and text around in `<>` characters to avoid null values (no more than one special character). When special character is empty, a part of path inside `<>` will be removed.

The default pattern is `\c-<\b->\t`. It will be replaced to `channame-boardname-threadnumber` if board code isn't empty, otherwise it will be replaced to `channame-threadnumber`.