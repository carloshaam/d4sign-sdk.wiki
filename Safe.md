```php
<?php

declare(strict_types=1);

require_once __DIR__ . '/vendor/autoload.php';

use D4Sign\D4Sign;
use D4Sign\Safe\CreateFolderFields;

$d4sign = new D4Sign(
    'live',
    'live_crypt',
    'https://sandbox.d4sign.com.br/api/v1', // sandbox
);

try {
    $fields = new CreateFolderFields('Nome da pasta ou subpasta');
    $fields->setUuidFolder('uuid-folder'); // optional

    $safe = $d4sign->safes()->createFolder('uuid-safe', $fields);

    echo print_r($safe->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $safes = $d4sign->safes()->listSafes();

    echo print_r($safes->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}