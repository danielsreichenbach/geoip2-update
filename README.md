# geoip2-update

[![Geoip2 Update](https://user-images.githubusercontent.com/25905384/111375423-4631ce00-86af-11eb-81a9-2bc4dab89068.png)](https://www.geodbase-update.com/?utm_source=github&utm_medium=organic&utm_campaign=github_project_page&utm_content=main_banner)

Geoip2 Update is a PHP tool for updating [Maxmind GeoLite2 and GeoIP2](https://www.maxmind.com/en/solutions/ip-geolocation-databases-api-services) databases
from your script, application or via Composer.

[![Latest Stable Version](https://img.shields.io/packagist/v/danielsreichenbach/geoip2-update)](https://packagist.org/packages/danielsreichenbach/geoip2-update)
[![GitHub downloads](https://img.shields.io/packagist/dt/danielsreichenbach/geoip2-update)](https://packagist.org/packages/danielsreichenbach/geoip2-update)

## INSTALLATION

```bash
 composer require danielsreichenbach/geoip2-update
```

## FEATURES

### 1. Updating GeoIP2 databases via Composer

To update Geoip2 databases via Composer, you can set up an update call in your 
`composer.json`.

Each time the `composer update` command is invoked, the library will check for
updates on the "maxmind.com" server and update the Geoip2 databases if
necessary.

You can also update only `GeoIP2` databases without updating all project
dependencies: `composer update danielsreichenbach/geoip2-update`.

### 2. Updating GeoIP2 databases from your PHP application

You can use this option to update `GeoIP2` databases from your PHP project, or
use `cron` on Linux, or use `Task Scheduler` on Windows.

Sample code :

```php
<?php

$account_id = 'YOUR ACCOUNT ID';
$key = 'YOUR MAXMIND LICENSE KEY';

require 'vendor/autoload.php'; // if installed with composer, otherwise `require 'src/Client.php';`

// configure
$client = new \danielsreichenbach\GeoIP2Update\Client(array(
    'account_id' => $id,
    'license_key' => $key,
    'dir' => __DIR__,
    'editions' => array('GeoLite2-Country'),
));
    
// run update
$client->run();

    // return update status and errors
var_dump(
    array(
        'update' => $client->updated(),
        'errors' => $client->errors(),
    ),
);

```


### 3. Simple, cross-platform and reliable

Does not depend on the operating system and can be used on hosting services and
production servers.

## LICENSE

Original code by Andrey Tronov published under the MIT License.

This fork is maintained by Daniel S. Reichenbach

This is free software, licensed under the MIT License.
