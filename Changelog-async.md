0.9.0.64-lite
---
* new feature
  * add support for watchlater feature
* improvements
  * try harder to get flv urls

0.9.0.60-lite-rc
---
* new feature
  * Apply CSS filter to html5 video
* bug fix
  * fix filename of `ColorPicker.css`
* improvements
  * better cors bypassing
  * update CommentCoreLibrary to git master ([jabbany/CommentCoreLibrary@`294a6f`](https://github.com/jabbany/CommentCoreLibrary/commit/294a6f68733fa1c0abd32e8e587d49eda1f87995))
  * manifest: **require at least chrome 55** (first version supporting async/await)
  * bilibiliVideoProvider: https by default
  * CommentCoreLibrary & ABPlayer.css: use rshadow class for write border

0.9.0.55-lite-beta
---
* size reduce
* bug fixes
  * force showing tags on generated pages
  * support https on generated pages
  * handle comment sender query failures
  * wait for DOMContentLoaded in generated pages
  * fix original swf & html5 player
* improvements 
  * add feature: use comments in history
  * add feature: scroll to player
  * better text shadow
  * format js

0.9.0.47-lite-beta
---
* remove dependencies and size reduce
  * remove jquery
  * use flexi instead of colpick
  * remove cookie.js
  * remove messagebox.min.js 
  * remove selectmodule.min.js 
* bug fixes
  * fix select style 
  * fix mirrorAndRotateHandler
  * follow ws video url redirect
  * wait for DOMContentLoaded in generated pages
  * fix original swf & html5 player
* improvements 
  * use runtime.getURL 
  * less web request
  * format js

0.9.0.34-lite-beta
---
* Update jQuery to 3.2.0
* Update flv.js to 1.2.0
* remove all live features
* move video info & url query to content scripts
* better network error handling
* add trackingBlock feature
* add video api replacement feature

things unavailable yet in `async` branch
---
* live-related feature (would **never** re-add this)
* sweetalert
* popup window
* `checkDynamic` feature
* Comment filter for ABPlayer