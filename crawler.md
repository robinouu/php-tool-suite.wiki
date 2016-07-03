<h1>Crawler</h1>This package maintains a suitable crawler for your needs.
You can get the result of an URL using crawler\_get\_url and crawler\_post\_url for basic operations.

Advanced browsing of website can also be done using crawler\_get\_page\_info and crawler\_crawl\_site

An example of a website crawler :

```php
crawler_crawl_site('http://www.wikipedia.com', function ($route, $page){
print $route . ' : ' . $page['title'] . "<br />";
});
```
&nbsp;<hr /><h2>crawler\_get\_url</h2>Gets the content of an URL<p><strong>Parameters :</strong></p><ul><li>string $url The URL to browse</li><li>array $headers An array of HTTP headers</li></ul><p><strong>Returned value : </strong>string The content of the page<br /></p><hr /><h2>crawler\_post\_url</h2>Gets the content of an URL using POST method<p><strong>Parameters :</strong></p><ul><li>string $url The URL to browse</li><li>type $datas The data to pass on the HTTP request</li></ul><p><strong>Returned value : </strong>string The content of the page<br /></p><hr /><h2>crawler\_load\_sitemap</h2>Gets all URLs from a website sitemap.

The method handles also links of multiple sitemap files.<p><strong>Parameters :</strong></p><ul><li>string $sitemapURL The sitemap URL</li><li>int $maxPages The max number of pages to load</li></ul><p><strong>Returned value : </strong>array An array of indexed URLs.<br /></p><hr /><h2>crawler\_get\_page\_info</h2>Gets meta information about a website page.<p><strong>Parameters :</strong></p><ul><li>string $url The website URL</li></ul><p><strong>Returned value : </strong>array An array of meta informations about the page :
'external_links' : an array of links that are not on the same domain
'internal_links' : an array of links that are on the same domain
'content' : the HTML content of the page
'title' : the <title /> tag of the page<br /></p>Loads all site webpages using sitemap interrogation.<p><strong>Parameters :</strong></p><ul><li>string $siteFirstLevelDomain The root URL of the site to load.</li><li>callable $callbackFoundURL The callback to use when page loaded.</li></ul>