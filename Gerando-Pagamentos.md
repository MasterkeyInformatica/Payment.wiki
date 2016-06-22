Para esta biblioteca, somente os tipos Boleto e Cartão de Crédito estão disponíveis

### Requisição de Pagamento com Boleto Bancário
```php
$params = [
    'paymentMethod'             => 'boleto',
    'senderEmail'               => 'email do cliente',
    'senderName'                => 'nome do cliente',
    'senderCPF'                 => 'cpf do cliente sem traço ou ponto',
    'senderAreaCode'            => 'ddd do cliente',
    'senderPhone'               => 'telefone do cliente',
    'shippingAddressPostalCode' => 'CEP do endereço de entrega',
    'shippingAddressStreet'     => 'Rua do endereço de entrega',
    'shippingAddressNumber'     => 'Número do endereço de entrega',
    'shippingAddressComplement' => 'Complemento do endereço de entrga',
    'shippingAddressDistrict'   => 'Bairro do endereço de entrega',
    'shippingAddressCity'       => 'Cidade do endereço de entrega',
    'shippingAddressState'      => 'Estado do endereço de entrega, exemplo : SP',
    "shippingAddressCountry"    => "BRA",
    'senderHash'                => 'Sender HASH', // Verificar no tópico abaixo
    'currency'                  => 'BRL',
    'shippingType'              =>  3, //Tipo de frete 1 – PAC, 2 – SEDEX, 3 - Desconhecido
    'shippingCost'              =>  'Valor do frete', // Decimal, com duas casas decimais separadas por ponto (ex 1234.56) maior que 0.00 e menor ou igual a 9999999.00;
    'itemId1'                   =>  'ID ou SKU do seu produto',
    'itemDescription1'          =>  'Descrição do produto',
    'itemAmount1'               =>  'Preço do produto', //Decimal com duas casas decimais separadas por ponto (ex1234.56) maior que 0.00 e menor ou igual a 9999999.00;
    'itemQuantity1'             =>  'Qty do produto' // Um número inteiro maior ou igual a 1 e menor ou igual a 999
];

//Requisitando a API.
$pagSeguroReturn = PagSeguro::doPayment($params);
```