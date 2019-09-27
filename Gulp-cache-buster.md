## Cache buster with gulp

> Check folder filesize then hash with md5.

```js

  const  md5          = require('md5'),      // MD5 hashing.
         fs           = require('fs'),

  var cache_buster = 0;

  fs.readdirSync(paths.sprites).forEach(element => {
    var stats = fs.statSync(paths.sprites + element);
    cache_buster += stats.size;
  });

  cache_buster = md5(cache_buster).substr(0, 8);

  // Build PNG sprites.
  var spriteData = src(paths.sprites + '*.png')
      .pipe(spritesmith({
        imgName: '../img/sprites-' + cache_buster + '.png',
        imgPath: '../img/sprites-' + cache_buster + '.png',
        cssName: '_sprites.scss',
        padding: 5,
        cssOpts: {functions: false}
    }));
```