## v1.1.0 - Oct 1, 2012

* Enabled ES5 'strict' mode
* Stricter equality checks / improve code
* Multiple player support - appropriate randomization by use of GUIDs
* Fix event handler binding on the player objects (both flash based and html5 enabled) - jQuery.tubeplayer.events
* Perform appropriate cleanup when destroying tubeplayer
* Added a tubeplayer debug console to help people debug issues & play with a basic tubeplayer example

## v1.0.4 - Nov 12, 2011

* Bug fixes for parsing videoID
* Support added for 'loop' parameter and annotations (iv_load_policy)

## v1.0.3 - Aug 14th, 2011

* Added theme and color support - dark/light with red/white
* Added 'start' attribute - default 0
* Added 'showinfo' attribute - default false
* Added 'modestbranding' attribute - default true
* Updated showControls, showRelated, autoPlay and autoHide to boolean from int

## v1.0.2 - Aug 3rd, 2011

* Add support for 'autoHide' parameter
* Added 'loadSWFObject' attribute: user specifies swfobject inclusion

## v1.0.1 - May 14th, 2011

* IE 7 and 8 fixes
* Simplify dependency by utilizing Google CDN for swfobject instead of requiring additional include
* Added videoEmbedURL and videoID to "data" object
* Added "videoId" convenience method
* New onErrorInvalidParameters method to handle final error case
* Added support for 'showControls' and 'showRelated' player attributes
* Enhanced multiple player support for iframe/html5 player
* New public method to get all players jQuery.tubeplayer.getPlayers()
* Fixed unmute - uses volume before muted now
* Special thanks to @Branden Smith for the first few fixes

## v1.0.0 - Feb 13th, 2011

* Note: This update is completely backwards compatible
* Support for HTML5 - IFRAME embedded player
* HTML5 by default now, if not supported will degrade to Flash player
* Added 'autoplay' and 'controls' properties for player init

## v0.9.4 - Sept 5th, 2010

* New event: 'size'; Now you can modify the player's size
* Add player 'wmode' default as transparent, to prevent z-index issues in IE (thanks @Daniel Brouse)

## v0.9.3 - Aug 20, 2010

* Fixed onError Handlers

## v0.9.2 - Aug 10, 2010

* Added 'player' method, to get direct access to the youtube player

## v0.9.1 - July 30, 2010

* Multiple player support
* Added 'onQualityChange' callback to defaults

## v0.9.0 - July 24, 2010

* Embed the API driven Flash YouTube Video Player - init/destroy
* Control the player - cue, play, pause, stop, seek, volume control, quality control and data retreival
* Give developer controls after each event is triggered
* Provide developer with state change friendly events (i.e. instead of state == -1, onPlayerUnstarted)
* Hooks for 'afterReady', 'stateChange', 'onError' and 'qualityChange' for the player
* Convenience methods for errors - onErrorNotFound, onErrorNotEmbeddable
* Browser support tested: Firefox 3.5+, Chrome 5, Opera 10, Safari 5, IE6+