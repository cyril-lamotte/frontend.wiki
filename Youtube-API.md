## Custom play/pause

```js
// Load API.
var tag = document.createElement('script');

tag.src = "https://www.youtube.com/iframe_api";
var firstScriptTag = document.getElementsByTagName('script')[0];
firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);
```

```js
// Called by YT iframe API.
window.onYouTubeIframeAPIReady = function() {

  jQuery('.youtube-wrap iframe').each(function() {

    // Get iframe Youtube
    var $iframeYT = jQuery(this)[0];

    // Get player via YT iframe API (loaded in mucem\templates\layout\html.html.twig)
    var player = new YT.Player($iframeYT); // Not working

    // Pause & play
    jQuery(this).parents('.youtube-wrap').find('.btn-video').click(function (event) {

      if (player.getPlayerState() != 1) {
        player.playVideo();

        jQuery(this).text('Pause');
        jQuery(this).addClass('js-pause');
      }
      else {
        player.pauseVideo();

        jQuery(this).text('Play');
        jQuery(this).removeClass('js-pause');
      }
    });

  });

};
```