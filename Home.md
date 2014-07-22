Welcome to the MediaEmbed wiki!

## Contribute
You can run the tests locally using phpunit (the phar file, for example):
```
php phpunit.phar
```

Contributions as PR - respecting the [coding standards of this project](http://www.dereuromark.de/resources-and-links/coding-standards/).

## TODOs
- Get embed local media working
- Support [oembed json files](http://zenverse.net/php-oembed-embed-videos) to get more media infos
- Complete tests for all 100+ servives (and cleanup)
- Optimize regex
- Optimize attributes and params
- Include more image() support

### Missing services
- veetle.com
- ...

### Services that are not includable
- godtube.com (only js snippet so far)
  ```html
  <script type="text/javascript" src="http://www.godtube.com/embed/source/ID.js?...></script>...
  ```

- ...