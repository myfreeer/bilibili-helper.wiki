0.8.16.16-dev:
---
- [general] sync to hd branch **without flv** [`1b8c37`](https://github.com/myfreeer/bilibili-helper/commit/1b8c37926a7c46d3319ab4d615dc0edd518f1c18)
- sync to version 0.8.16.16 by jjj201200 [`016727`](https://github.com/myfreeer/bilibili-helper/commit/01672703780aebc3eb986c2407a4d96646a16525)

##0.8.16.5:
- size reduce
- bug fixes
- continue if comment filter fails
- separate live scripts to have better performance
- wait longer for generated pages
- another appsec for flv download (from [you-get](https://github.com/soimort/you-get))

##0.8.16.5-preview3:
- go back to swf player when fails to get cid 
- added opinion to load xml from custom url
- some ui changes with sweetalert
- optimized code

##0.8.16.5-preview2:
- updated [ABPlayer](https://github.com/jabbany/ABPlayerHTML5)
- file name changes
- optimized live.css
 
##0.8.16.5-preview:
- optimized options.html for low-resolution screens
- added [comment filter](https://github.com/zacyu/bilibili-helper/pull/231) by [ilufang](https://github.com/ilufang)
- minified all images using [Leanify](https://github.com/JayXon/Leanify)
- [minor change](https://github.com/myfreeer/bilibili-helper/commit/481484f02289fe0810ee24a1044c8296910c8de3#diff-f9b12bd72f40c9b8ed144484f0f12a5fR256) that may make the html5 video load faster

##0.8.16.4-fix2:
- supports new version of favlist 
- using [dev-cssonly](https://github.com/jabbany/CommentCoreLibrary/tree/dev-cssonly) branch of [CommentCoreLibrary](https://github.com/jabbany/CommentCoreLibrary) for better animation and lower cpu cost
- new style of template.html
- text-shadow added for comments
- go back to swf player if video resolving fails
- get back audio extract using bilibilijj **[UNSTABLE FEATURE]**
- add cover download feature

##0.8.16.4-fix:
- fix opinion dlquality fails and some bangumi

##0.8.16.4:
- fix interface.bilibili.com/playurl checksum error
- synced to newest code from https://github.com/zacyu/bilibili-helper

##0.8.15.3:
- get back checkDynamic (cookies permission required, disabled by default)
- fix comment user query
- synced to newest code
- back to regular version (re-install required)

##0.8.14:
- fix live issues
- size reduced (using Leanify)
- firefox 48 WebExtension compatible by [SquallATF](https://github.com/SquallATF)

##Ealier:
- delay load ass for better performance 
- fix bug with not standardized XML
- completely remove analytics code
- remove auto-update feature
- remove contextMenus
- reduce permissions