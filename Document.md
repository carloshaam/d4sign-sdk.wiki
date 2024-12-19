```php
<?php

declare(strict_types=1);

require_once __DIR__ . '/vendor/autoload.php';

use D4Sign\D4Sign;
use D4Sign\Document\UploadDocumentFields;
use D4Sign\Document\DownloadDocumentFields;
use D4Sign\Utils\D4SignDocumentPhase;

$d4sign = new D4Sign(
    'live',
    'live_crypt',
    'https://sandbox.d4sign.com.br/api/v1', // sandbox
);

$filePath = '/path/to/filename.pdf';

try {
    $fields = new UploadDocumentFields($filePath);
    $fields->setUuidFolder('uuid-folder'); // optional
    $document = $d4sign->documents()->uploadDocumentToSafe('uuid-safe', $fields);

    echo print_r($document->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $fields = new UploadDocumentFields($filePath);
    $document = $d4sign->documents()->uploadRelatedDocument('uuid-document', $fields);

    echo print_r($document->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $documents = $d4sign->documents()->listDocuments();

    echo print_r($documents->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $documents = $d4sign->documents()->listDocumentsByPhase(D4SignDocumentPhase::PHASE_WAITING_FOR_SIGNATURES);

    echo print_r($documents->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $templates = $d4sign->documents()->listTemplates();

    echo print_r($templates->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $fields = new DownloadDocumentFields();
    $fields->setType('PDF'); // optional
    $fields->setLanguage('en'); // optional
    $fields->setDocument(true); // optional

    $document = $d4sign->documents()->downloadDocument('uuid-document', $fields); // $fields pode ser omitido

    echo print_r($document->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}
```