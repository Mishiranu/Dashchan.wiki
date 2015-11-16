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
* `\b` — *Board code* (`b`, `g`, ...)
* `\t` — Thread identifier (`625219`, ...)
* `\e` — *Thread title* (`Dashchan thread`, ...)

Italicized special characters may take `null` value. You can put them and text around in `<>` characters to avoid empty values (no more than one special character). When special character is empty, a part of path inside `<>` will be removed.

The default pattern is `\c-<\b->\t`.  
On `2ch.hk` on `mobi` in thread `625219` pattern will be replaced with `dvach-mobi-625219`.  
On `arhivach.org` in thread `117403` pattern will be replaced with `arhivach-117403`. A board code always takes `null` value, so `null-` part is removed according to pattern.