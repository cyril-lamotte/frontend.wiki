Cette exemple prends des screenshot d'un ensemble de page.

```js
const puppeteer = require('puppeteer');

let settings = {
  base_url: 'https://myurl.jouve.com',
  urls: [
    {
      url: '/bienvenue',
      custom: async function(page, i) {

        // Get links url.
        let content = await page.evaluate((page, i) => {

          let url_array = [];
          let links = document.querySelectorAll('.welcome__links a');
          links.forEach(function(item) {
            url_array.push(item.getAttribute('href'));
          });

          return url_array;

        });

        await content.forEach(async function(url) {
          await processURL(page, { url: url, custom: async function() {} }, i + 'a');
        });

        return true;

      }
    },
    // {
    //   url: 'user',
    //   custom: function() {

    //   }
    // },
    // {
    //   url: 'accueil',
    //   custom: function() {
    //     console.log('custom acceuil');
    //   }
    // },
    {
      url: '/user/password',
      custom: function() {}
    },

    {
      url: '404',
      custom: function() {}
    },
    {
      url: '/',
      custom: function() {}
    },
    {
      url: 'articles',
      custom: function() {}
    },
    {
      url: 'photos',
      custom: function() {}
    },
    {
      url: 'evenements',
      custom: function() {}
    },
    {
      url: 'membres',
      custom: function() {}
    },
    {
      url: 'user/1',
      custom: function() {}
    },
    {
      url: 'user/37',
      custom: function() {}
    },
    {
      url: 'user/24',
      custom: function() {}
    },
    {
      url: 'user/15',
      custom: function() {}
    },
    {
      url: 'user/51/edit',
      custom: function() {}
    },
  ]
};


(async () => {

  // Init browser.
  const browser = await puppeteer.launch({
    headless: true,
    devtools: false,
    args: [ '--ignore-certificate-errors' ]
  });

  // Connect to the website.
  const page = await browser.newPage();
  await page.goto(settings.base_url);
  await page.authenticate({
    username:"my-usermname",
    password:"my-password"
  });

  // Define viewports.
  var mobile = {
    width: 320,
    height: 1000,
    deviceScaleFactor: 2,
    isMobile: true,
    hasTouch: true,
  };

  var desktop = {
    width: 1920,
    height: 1000,
    deviceScaleFactor: 1
  };

  await page.setViewport(desktop);

  // Process URLs.
  var i = 1;
  for (const page_data of settings.urls) {
    await processURL(page, page_data, i);
    i++;
  }

  await browser.close();

})();


function sanitize(string) {
  return string.replace(/[\s\|/]/g, '-').toLowerCase();
}


async function processURL(page, page_data, i) {

  console.log('process :', i, settings.base_url + page_data.url);

  var page_name = sanitize(page_data.url);

  // Mesure performances.
  // await page.tracing.start({
  //   path: 'traces/' + i + '--' + page_name + '.json',
  //   screenshots: true
  // });

  console.log('go to url', i);

  console.log('url' + i, settings.base_url + page_data.url);
  await page.goto(settings.base_url + page_data.url, {waitUntil: 'networkidle2'});
  await page.waitFor(1000);



  // Take screenshots.
  await page.screenshot({
    path: 'screenshots/' + i + '-' + page_name + '.png',
    fullPage: true
  });

  console.log('screenshot taken', i);

  // await page.tracing.stop();

  console.log('endprocess', i);

  console.log('custom code', i);

  await page_data.custom(page, i);

  console.log('end custom code', i);


/*
  if (page_data.url == 'accueil') {

    let content = await page.evaluate(() => {

      let links = [];
      let main_menu = document.querySelectorAll('.block-main-nav .menu-main a');

      main_menu.forEach(function(item) {
        links.push(item.getAttribute('href'));
      });

      return links;

    });

    //console.log(content);

    content.forEach(function(item) {
      console.log(item);
    });

  }


  if (page_data.url == 'decouvrir-le-club') {
    await page.keyboard.down('End');
    await page.waitFor(1000);

    await page.screenshot({
      path: 'screenshots/' + i + '-' + page_name + '--animations-ended.png',
      fullPage: true
    });

  }

  if (page_data.url == 'user') {

    await page.focus('#edit-name')
    await page.keyboard.type('membre2');
    await page.focus('#edit-pass')
    await page.keyboard.type('membre2');
    await page.focus('#edit-submit');

    await page.screenshot({
      path: 'screenshots/' + i + '-' + page_name + '--input.png',
      fullPage: true
    });

    await Promise.all([
      page.click('#edit-submit'),
      page.waitForNavigation({ waitUntil: 'networkidle2' }),
    ]);

    page.screenshot({
      path: 'screenshots/' + i + '-' + page_name + '--logged-in.png',
      fullPage: true
    });

  }
  */

};
```