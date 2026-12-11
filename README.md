# Web Scraping With PHP 

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[<img src="https://img.shields.io/static/v1?label=&message=PHP&color=brightgreen" />](https://github.com/topics/php) [<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping) 

- [What is web scraping with PHP?](#what-is-web-scraping-with-php)
- [Installing Prerequisites](#installing-prerequisites)
- [Making an HTTP GET request](#making-an-http-get-request)
- [Web scraping in PHP with Goutte](#web-scraping-in-php-with-goutte)
- [Web scraping with Symfony Panther](#web-scraping-with-symfony-panther)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

PHP is a general-purpose scripting language and one of the most popular options for web development. For example, WordPress, the most common content management system to create websites, is built using PHP.

PHP offers various building blocks required to build a web scraper, although it can quickly become an increasingly complicated task. Conveniently, there are many open-source libraries that can make web scraping with PHP more accessible.

This article will guide you through the step-by-step process of writing various PHP web scraping routines that can extract public data from static and dynamic web pages

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/web-scraping-php?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877).

## What is web scraping with PHP?

Web scraping with PHP means using PHP's HTTP tooling and an HTML parsing library to collect
public web data — which is worth doing when PHP is already your stack, rather than standing up a
Python service beside it.

This guide covers the two libraries that matter. Goutte layers a browser-like API over Guzzle
and Symfony's DomCrawler, giving you CSS selectors, forms and link following over static pages.
Symfony Panther drives a real Chrome or Firefox through WebDriver, which is what you need when
the content only exists after JavaScript has run.

## Installing Prerequisites

```sh
# Windows
choco install php
choco install composer
```

or 

```sh
# macOS
brew install php
brew install composer
```

## Making an HTTP GET request

```php
<?php
$html = file_get_contents('https://books.toscrape.com/');
echo $html;
```

## Web scraping in PHP with Goutte

```sh
composer init --no-interaction --require="php >=7.1"
composer require fabpot/goutte
composer update
```

```php
<?php
require 'vendor/autoload.php';
use Goutte\Client;
$client = new Client();
$crawler = $client->request('GET', 'https://books.toscrape.com');
echo $crawler->html();
```

### Locating HTML elements via CSS Selectors

```php
echo $crawler->filter('title')->text(); //CSS
echo $crawler->filterXPath('//title')->text(); //XPath
```

### Extracting the elements

```php
function scrapePage($url, $client){
    $crawler = $client->request('GET', $url);
    $crawler->filter('.product_pod')->each(function ($node) {
            $title = $node->filter('.image_container img')->attr('alt');
            $price = $node->filter('.price_color')->text();
            echo $title . "-" . $price . PHP_EOL;
        });
    }
```



### Handling pagination

```php
function scrapePage($url, $client, $file)
{
   //...
  // Handling Pagination
    try {
        $next_page = $crawler->filter('.next > a')->attr('href');
    } catch (InvalidArgumentException) { //Next page not found
        return null;
    }
    return "https://books.toscrape.com/catalogue/" . $next_page;
}
```

### Writing Data to CSV

```php
function scrapePage($url, $client, $file)
{
    $crawler = $client->request('GET', $url);
    $crawler->filter('.product_pod')->each(function ($node) use ($file) {
        $title = $node->filter('.image_container img')->attr('alt');
        $price = $node->filter('.price_color')->text();
        fputcsv($file, [$title, $price]);
    });
    try {
        $next_page = $crawler->filter('.next > a')->attr('href');
    } catch (InvalidArgumentException) { //Next page not found
        return null;
    }
    return "https://books.toscrape.com/catalogue/" . $next_page;
}
$client = new Client();
$file = fopen("books.csv", "a");
$nextUrl = "https://books.toscrape.com/catalogue/page-1.html";
while ($nextUrl) {
    echo "<h2>" . $nextUrl . "</h2>" . PHP_EOL;
    $nextUrl = scrapePage($nextUrl, $client, $file);
}
fclose($file);
```



## Web scraping with Symfony Panther

```sh
composer init --no-interaction --require="php >=7.1" 
composer require symfony/panther
composer update
brew install chromedriver
```

### Sending HTTP requests with Panther

```php
<?php
require 'vendor/autoload.php';
use \Symfony\Component\Panther\Client;
$client = Client::createChromeClient();
$client->get('https://quotes.toscrape.com/js/');
```

### Locating HTML elements via CSS Selectors

```php
    $crawler = $client->waitFor('.quote');
    $crawler->filter('.quote')->each(function ($node) {
        $author = $node->filter('.author')->text();
        $quote = $node->filter('.text')->text();
       echo $autor." - ".$quote
    });
```

### Handling pagination

```php
while (true) {
    $crawler = $client->waitFor('.quote');
…
    try {
        $client->clickLink('Next');
    } catch (Exception) {
        break;
    }
}
```

### Writing data to a CSV file

```php
$file = fopen("quotes.csv", "a");
while (true) {
    $crawler = $client->waitFor('.quote');
    $crawler->filter('.quote')->each(function ($node) use ($file) {
        $author = $node->filter('.author')->text();
        $quote = $node->filter('.text')->text();
        fputcsv($file, [$author, $quote]);
    });
    try {
        $client->clickLink('Next');
    } catch (Exception) {
        break;
    }
}
fclose($file);
```



If you wish to find out more about web scraping with PHP, see our [blog post](https://oxylabs.io/blog/web-scraping-php?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Plain HTTP requests | `file_get_contents` and cURL, and where each one runs out of road |
| Goutte crawling | A browser-like client with cookies, redirects and form handling |
| CSS selector queries | Elements located with `filter()` rather than string matching |
| Pagination | Following a next link until it stops existing, which is most of a real crawl |
| Dynamic pages | Symfony Panther driving a real browser for JavaScript-rendered content |
| CSV output | Parsed rows written out with `fputcsv` as the crawl runs |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Goutte or Panther?

Goutte for pages whose content is in the HTML response — it is far faster, since no browser starts. Panther when the page builds itself client-side. Both are covered below, against the same target, so the difference is easy to see.

### Is Goutte still maintained?

Goutte was archived upstream and its functionality moved into Symfony's `BrowserKit` and `HttpBrowser` components. The API in the examples below is essentially unchanged, so the code carries over to `Symfony\\Component\\BrowserKit\\HttpBrowser`.

### How do I use a proxy from PHP?

Guzzle — which Goutte sits on — takes a `proxy` request option; Panther passes proxy arguments through to the browser. See [guzzle-proxy](https://github.com/oxylabs/guzzle-proxy) and [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877).

### Can I skip the browser and still get rendered pages?

Yes. [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877) renders the page server-side and returns the finished HTML, Markdown or structured JSON, so Goutte-style parsing works on content that would otherwise need Panther.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877) — managed fetching and rendering, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877)
- [Web scraping with PHP](https://oxylabs.io/blog/web-scraping-php?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877) — the full write-up of this tutorial
- [Guzzle proxy integration](https://github.com/oxylabs/guzzle-proxy)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-php&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
