```php
<?php

declare(strict_types=1);

require_once __DIR__ . '/vendor/autoload.php';

use D4Sign\D4Sign;

$d4sign = new D4Sign(
    'live',
    'live_crypt',
    'https://sandbox.d4sign.com.br/api/v1', // Sandbox
);

$filePath = '/path/to/filename.pdf';

try {
    $safes = $d4sign->documents()->uploadDocumentToSafe('3904ec62-4d4a-4bda-9df2-d48dc6105cbd', [
        'uuid_folder' => '3084c309-96aa-422e-9607-f587a319ca17', // Optional
        'file' => $filePath,
    ]);

    echo print_r($safes->json(), true);
} catch (\Exception $e) {
    echo 'Error during upload: ' . $e->getMessage();
}

try {
    $document = $d4sign->documents()->listDocuments();

    echo print_r($document->json(), true);
} catch (\Exception $e) {
    echo 'Error finding documents: ' . $e->getMessage();
}
```