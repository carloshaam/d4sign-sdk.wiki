
```php
<?php

declare(strict_types=1);

require_once __DIR__ . '/vendor/autoload.php';

use D4Sign\D4Sign;
use D4Sign\Signatory\RemoveSignatoryFields;
use D4Sign\Signatory\SignatoriesCollection;
use D4Sign\Signatory\ListSignatoriesFields;
use D4Sign\Signatory\CreateSignatoryFields;
use D4Sign\Signatory\UpdateSignatoryAccessCodeFields;
use D4Sign\Signatory\UpdateSignatoryEmailFields;
use D4Sign\Signatory\UpdateSignatorySmsNumberFields;

$d4sign = new D4Sign(
    'live',
    'live_crypt',
    'https://sandbox.d4sign.com.br/api/v1', // sandbox
);

try {
    $signer1 = new CreateSignatoryFields(
        'email@signatario.com',
        1
    );
    $signer1->setExtraAuthPix('Nome do signatário', 'Número do CPF');
    $signer1->setUploadDocument('Documento teste');

    $signer2 = new CreateSignatoryFields(
        'email@signatário.com',
        2
    );
    $signer2->setVideoselfie(1);
    $signer2->setD4signScoreDenatran(
        'Nome do signatário',
        'CPF do signatário',
        85
    );

    $signerCollection = new SignatoriesCollection();
    $signerCollection->addSigner($signer1);
    $signerCollection->addSigner($signer2);

    $listSignatoriesFields = new ListSignatoriesFields($signerCollection);
    $signatory = $d4sign->signatories()->createSignatoryList('uuid-document', $listSignatoriesFields);

    echo print_r($signatory->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $fields = new UpdateSignatoryEmailFields(
        'emailantigo@signatario.com',
        'emailnovo@signatario.com',
        'Código do signatário' // Código é encontrado listando os signatários de um documento.
    );
    $signatory = $d4sign->signatories()->updateSignatoryEmail('uuid-document', $fields);

    echo print_r($signatory->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $fields = new UpdateSignatorySmsNumberFields(
        'email@signatario.com',
        'Telefone do signatário',
        'Código do signatário' // Código é encontrado listando os signatários de um documento.
    );
    $signatory = $d4sign->signatories()->updateSignatorySMSNumber('uuid-document', $fields);

    echo print_r($signatory->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $fields = new UpdateSignatoryAccessCodeFields(
        'email@signatario.com',
        'Código do signatário' // Código é encontrado listando os signatários de um documento.
    );
    $fields->setPasswordCode('teste'); // optional

    $signatory = $d4sign->signatories()->updateSignatoryAccessCode('uuid-document', $fields);

    echo print_r($signatory->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}

try {
    $fields = new RemoveSignatoryFields(
        'email@signatario.com',
        'Código signatário' // Código é encontrado listando os signatários de um documento.
    );

    $signatory = $d4sign->signatories()->removeSignatory('uuid-document', $fields);

    echo print_r($signatory->json(), true);
} catch (\Exception $e) {
    echo $e->getMessage();
}
```