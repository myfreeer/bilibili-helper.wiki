See [commits](https://github.com/myfreeer/bilibili-helper/commits/hd) for full Changelog
0.8.16.16-hd-beta:
---
- [bilibili_injected.js] faster user query [`268f24`](https://github.com/myfreeer/bilibili-helper/commit/268f248f936c3130cf9bb2236689202c47128b72) [`5981c7`](https://github.com/myfreeer/bilibili-helper/commit/5981c76e75f306d2650897bdc959191ba47f5459) 
- [bilibili_injected.js] remove debug log [`da1d6f`](https://github.com/myfreeer/bilibili-helper/commit/da1d6fc0ae0fcdb164bbfad6afdb8494f7c741e3)
- [bilibili_injected.js] partly refactor [`5c7f76`](https://github.com/myfreeer/bilibili-helper/commit/5c7f765a06239ca3d558e844adb2da9a46f34f83)
 - [bilibili_injected.js] merge `biliHelper.switcher.html5ld` and `html5ld` into `biliHelper.switcher.html5`
 - [bilibili_injected.js] better html5VideoUrl
 - [bilibili_injected.js] separate comment xml parser to function `parseXmlSafe`
 - [bilibili_injected.js] merge urls for comments to `biliHelper.commentsUrl`
 - [bilibili_injected.js] size reduce
- [bilibili_injected.js] better ass generating [`d3a625`](https://github.com/myfreeer/bilibili-helper/commit/d3a625b1a7d6cc3c3d89ea0cdf20a4814c1f644e)
- [bilibili_injected.js] bug fix on player switching [`2e6b8e`](https://github.com/myfreeer/bilibili-helper/commit/2e6b8e459acb45029981f37c6f248c75eb77ab0f)
- [flv] stop when player switched [`75faf0`](https://github.com/myfreeer/bilibili-helper/commit/75faf08027d40b3fa2d42d5d633487d8f2be3508)
- [flv] size reduce [`7886d3`](https://github.com/myfreeer/bilibili-helper/commit/7886d31ef9b99b2d145640983894ee314c1a8448)
- [background.js] remove unused code [`3b98f2`](https://github.com/myfreeer/bilibili-helper/commit/3b98f2dce53e726d9b3e93aa8f75edd3659bc502) [`3e75c4`](https://github.com/myfreeer/bilibili-helper/commit/3e75c4346287bf8e0803738d85b9414ff478f7ca)
- [background.js]refactor `getDownloadLink` with fetch [`2533c1`](https://github.com/myfreeer/bilibili-helper/commit/2533c11ee745d7d3d9443749f85c40e3bd2eb5e3)
- [background.js] fix fetch credentials	[`c0d2a8`](https://github.com/myfreeer/bilibili-helper/commit/c0d2a864dc7e47f2457ec3eec2b98f08c3271ebd)

0.8.16.16-hd-dev
---
- sync to [zacyu@`5571f60`](https://github.com/zacyu/bilibili-helper/commit/5571f60490905e9e77dd9bafb16e2e6d7a53a818)
- [general] improvements
 - [bilibili_injected.js] better html5 load [`da8aba`](https://github.com/myfreeer/bilibili-helper/commit/da8aba299c12a26e10b171720bf12df604e6d59f)
 - [bilibili_injected.js] fix comment sender query for xml with incorrect format [`da8aba`](https://github.com/myfreeer/bilibili-helper/commit/da8aba299c12a26e10b171720bf12df604e6d59f)
 - [bilibili_injected.js] improve user query [`4452b4`](https://github.com/myfreeer/bilibili-helper/commit/4452b46f1be6886f49730dfe6b213e0ce8070650)
 - [bilibili_injected.js]get local mid  [`7af5b2`](https://github.com/myfreeer/bilibili-helper/commit/7af5b291a08589b710b562f418e07710b79be6cc)
 - [bilibili_injected.js] add sessionStorage for user hash [`582dcc`](https://github.com/myfreeer/bilibili-helper/commit/582dcc7c072a1f11ea8a2a6bbd3580e51ae22b98)
 - [ABPlayer] remove the XML invalid characters [`0f1439`](https://github.com/myfreeer/bilibili-helper/commit/0f14397a66475c6d6abbd3df2b0f993dccf645d4)
 - [background.js] less web request [`da8aba`](https://github.com/myfreeer/bilibili-helper/commit/da8aba299c12a26e10b171720bf12df604e6d59f)
 - [general] better support for iframes [`0602ea`](https://github.com/myfreeer/bilibili-helper/commit/0602ea72a44eb90488aadb2cf85afee86df2957b)
 - [ABPlayer] better fullscreen support [`d27a5e`](https://github.com/myfreeer/bilibili-helper/commit/d27a5eb30de6e9fbff7e16b0cbf70f5dafa8118a)
 - [manifest.json] change content_scripts [`6e4a6e`](https://github.com/myfreeer/bilibili-helper/commit/6e4a6e0cf03692f9227b587c167df71c5167e258)
- [flv] fix some bangumi [`da8aba`](https://github.com/myfreeer/bilibili-helper/commit/da8aba299c12a26e10b171720bf12df604e6d59f)
- size reduce [`5bfa67`](https://github.com/myfreeer/bilibili-helper/commit/5bfa6749dfb094d69af8fa29af2869b8dbbf77f4)

0.8.16.5-hd-beta4:
-
- [general] dealing with bad network conditions
 	- [flv] retry on /rate=10$/ [`9e6634`](https://github.com/myfreeer/bilibili-helper/commit/9e6634be728fafa97aa09199f7ecf1e3229255a7) [`b623ab`](https://github.com/myfreeer/bilibili-helper/commit/b623abe638578b9fe9312689b27a65eaab7db4e7)
	- [flv] retry when received nothing [`8e2698`](https://github.com/myfreeer/bilibili-helper/commit/8e269823e8e90d47414efbaa1c078f16199fdeb9)
- [general] improvments
	- [general] https support [`989829`](https://github.com/myfreeer/bilibili-helper/commit/9898294a47c0dff774ea602e7ac5d2ee1fcf6c33)
	- [bilibili_injected.js] video rotation [`0eb412`](https://github.com/myfreeer/bilibili-helper/commit/0eb412e44dc5d908b13562369d9d78ff943f1182)  [`df32b6`](https://github.com/myfreeer/bilibili-helper/commit/df32b66acfea860add4753aec964dab9c94dff14)
	- [bilibili_injected.js] mirroring video [`0eb412`](https://github.com/myfreeer/bilibili-helper/commit/0eb412e44dc5d908b13562369d9d78ff943f1182)
	- [bilibili_injected.js] get real video size [`0eb412`](https://github.com/myfreeer/bilibili-helper/commit/0eb412e44dc5d908b13562369d9d78ff943f1182)
	- [bilibili_injected.js] better player switcher [`d07839`](https://github.com/myfreeer/bilibili-helper/commit/d07839380fd5176b72dc9801c255bc14dbd642e5)
-  [general] bug fix
	- [background.js] fix cors [`2fc01b`](https://github.com/myfreeer/bilibili-helper/commit/2fc01bcf13eb83265401a3c0f2354d06cbb37517)
	- [flv] better loop fix [`e7decf`](https://github.com/myfreeer/bilibili-helper/commit/e7decf5cdd3ea590dd1d84bc9682d102970fd233) [`22b64d`](https://github.com/myfreeer/bilibili-helper/commit/22b64dfddb64315eb63b86d0a56cf13c7335f5e6)
	- [html5] fix low-res mp4 [`adba4b`](https://github.com/myfreeer/bilibili-helper/commit/adba4ba7f8eaa520a2f44b0be15064e7dd5209bf) [`0025b6`](https://github.com/myfreeer/bilibili-helper/commit/0025b687c36358bcf558d1a45a148ac328f15e12) [`73e568`](https://github.com/myfreeer/bilibili-helper/commit/73e568447d43f4e5885e226bbd5f3cf2d04fe999)
	- [html5] fix official html5 player [`fbe5d6`](https://github.com/myfreeer/bilibili-helper/commit/fbe5d6401b3018db097fab60c3221db989222dbe)
	- [flv] fix link replace [`6feb3d`](https://github.com/myfreeer/bilibili-helper/commit/6feb3d6edfe7eee2d1e9a87f0d74d0a15cce3f57)

##0.8.16.5-hd-beta3:
- [general] dealing with bad network conditions
	- [bilibili_injected.js] retry on error [`87a29e`](https://github.com/myfreeer/bilibili-helper/commit/87a29e0cad3cf34c239626d10c156837b1dd766b)
	- [background.js] add xhr timeout [`51ece7`](https://github.com/myfreeer/bilibili-helper/commit/51ece7683601dff847a9fc04e3b63353a21d6aaf)
	- [background.js] fix xhr retry [`7df641`](https://github.com/myfreeer/bilibili-helper/commit/7df641583149936c32f9dfa351b8b167252a9598)
	- [flv] better xhr timeout [`b6e3f7`](https://github.com/myfreeer/bilibili-helper/commit/b6e3f7b7d5302541f876635cd3dbd67c924a436c)
- [general] improvements 
	- [ccl] better color for text shandow [`87a29e`](https://github.com/myfreeer/bilibili-helper/commit/87a29e0cad3cf34c239626d10c156837b1dd766b)
	- [ccl] size reduce [`87a29e`](https://github.com/myfreeer/bilibili-helper/commit/87a29e0cad3cf34c239626d10c156837b1dd766b)
	- [ccl] judge brightness by Relative luminance  [`1b8e89`](https://github.com/myfreeer/bilibili-helper/commit/1b8e89739647bf3c3ec698b296e11ac66490e8ae)
	- [html5] try to play in html5 if only flv available  [`850ac4`](https://github.com/myfreeer/bilibili-helper/commit/850ac4feff28f9c00b8d90140c3111b5189069b2)
	- [template.html] size reduce [`51f302`](https://github.com/myfreeer/bilibili-helper/commit/51f302f110e6ce26fbebb9c6a6dfaa9732681c2e)
	- [download] replace download link with larger rate  [`ed760b`](https://github.com/myfreeer/bilibili-helper/commit/ed760b0a860e0ea574f4c2d86f587465e023efe6)
	- [general] try to have less permissions [`936af9`](https://github.com/myfreeer/bilibili-helper/commit/936af917a221a2aa19f4553ed477308026e06361)
-  [general] bug fix
	-  [popup.js] typo fix  [`addc2b`](https://github.com/myfreeer/bilibili-helper/commit/addc2bf56253876ae450efdbf548798cc824d208)
	- [flv] stop prefetch on sourceBuffer error  [`5b1cbd`](https://github.com/myfreeer/bilibili-helper/commit/5b1cbda91ee98b34e04e678f63f526b2956341d2)
	- [background.js] fix resolvePlaybackLink  [`597687`](https://github.com/myfreeer/bilibili-helper/commit/597687d3975977c6fc26236ee991dd05ad535502)
	- [background.js] fix xhr retry [`7df641`](https://github.com/myfreeer/bilibili-helper/commit/7df641583149936c32f9dfa351b8b167252a9598)
	- [flv] go back to mp4 on sourceBuffer error  [`8bfd65`](https://github.com/myfreeer/bilibili-helper/commit/8bfd6567249d87bc7ab3a86ffb588dfaa5ff5f5f)
	- [bilibili_injected.js] comment user query fix  [`e886b7`](https://github.com/myfreeer/bilibili-helper/commit/e886b7821c40375127f3a62f804264ca92d81ea3)
	- [flv] bug fix [`1d4f6f`](https://github.com/myfreeer/bilibili-helper/commit/1d4f6f454dc51e2058cc94fcbc8435000b93ca12) [`855800`](https://github.com/myfreeer/bilibili-helper/commit/855800ae120f7840a0d54f069594d1564a777936)

##0.8.16.5-hd-beta2:
- [general] dealing with bad network conditions
	- [flv] better xhr timeout (assuming the network speed is faster than 256kbps, [`75be76`](https://github.com/myfreeer/bilibili-helper/commit/75be76a9c30e4a62341e3ef8d4afd6ba03cf6f31) [`f20ec3`](https://github.com/myfreeer/bilibili-helper/commit/f20ec34cdff72c998da369bee245d88ec81920fd) [`a04236`](https://github.com/myfreeer/bilibili-helper/commit/a04236269dccbecdbe8f4c628f83e797a82f5007) ) 
	- [flv] adjust tryPrefetch interval ([`edae06`](https://github.com/myfreeer/bilibili-helper/commit/edae06d822e54988503b95e7156a903d03499243))
	- [flv] try to retry on fetch fails ([`46be99`](https://github.com/myfreeer/bilibili-helper/commit/46be994cf7ab98d214f873d6a92a46583ee768ce))
	- [bundle.js] wait shorter to retry ([`87427f`](https://github.com/myfreeer/bilibili-helper/commit/87427f921ce1c0410a1aa65558ccb3d0d00973b8))
	- [background.js] retry on xhr error ([`87427f`](https://github.com/myfreeer/bilibili-helper/commit/87427f921ce1c0410a1aa65558ccb3d0d00973b8))
	- [background.js] retry when getFileData fails ([`8ad3ae`](https://github.com/myfreeer/bilibili-helper/commit/8ad3aecd7e12469c0c23341f4f74866fa6a6a806))
	- [bilibili_injected.js] load faster ([`8ad3ae`](https://github.com/myfreeer/bilibili-helper/commit/8ad3aecd7e12469c0c23341f4f74866fa6a6a806))
	- [html5] retry on xhr failure ([`c1798c`](https://github.com/myfreeer/bilibili-helper/commit/c1798c7cafc942e8a46b84af26de8a3d13557a7e))
-  [download] improved download
	- [download] another style of file name ([`dff562`](https://github.com/myfreeer/bilibili-helper/commit/dff56218c10399d4bee516773d1394baab85fdd4))
	- [download] try to use the same link as playback ([`68216a`](https://github.com/myfreeer/bilibili-helper/commit/68216a6306dc1c6e060b1ea38149a773c2d53730))
	- [bilibili_injected.js] change document.title for compatibility with 3rd-party download tools ([`87427f`](https://github.com/myfreeer/bilibili-helper/commit/87427f921ce1c0410a1aa65558ccb3d0d00973b8))
- [html5] better textShadow for comments ([`c74fc3`](https://github.com/myfreeer/bilibili-helper/commit/c74fc3fcc7a09eb44b867a73e349624f2750ea95))

##0.8.16.5-hd-beta:
- support of [official html5 player](http://www.bilibili.com/html/help.html#p) ([`36a9ab`](https://github.com/myfreeer/bilibili-helper/commit/36a9abb9ecb193aba695b8ab12c7f5830bcc0ca8) [`33386e`](https://github.com/myfreeer/bilibili-helper/commit/33386e016b9f04c06d79f7fc9ef974277a462e07))
- can [adjust playback speed](http://www.w3school.com.cn/tags/av_prop_playbackrate.asp) for html5 player ([`c8d617`](https://github.com/myfreeer/bilibili-helper/commit/c8d617c7529d219e515dde76ff28d0d28db84759))
- go back to mp4 when flv is not available ([`1864da`](https://github.com/myfreeer/bilibili-helper/commit/1864da2578de85f825583253560123528bf71dc3))
- fix some trimmed mode 7 comments ([myfreeer/CommentCoreLibrary@`f2a6aa9`](https://github.com/myfreeer/CommentCoreLibrary/commit/f2a6aa945774e7f23a86d4aa6ca1392c6c241bf3))
- fix in bad network condition (not slow network) ([myfreeer/mama-hd@`249ee9e`](https://github.com/myfreeer/mama-hd/commit/249ee9ee266558c0781a2f33e6f88e0abe7cb479)
- code clean & format

##0.8.16.5-hd:
- hd flv support(see [hd](https://github.com/myfreeer/bilibili-helper/tree/hd) branch and [mama-hd](https://github.com/nareix/mama-hd) project)
- low-res mp4 support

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