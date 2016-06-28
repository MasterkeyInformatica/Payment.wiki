Para esta biblioteca, somente os tipos Boleto e Cartão de Crédito estão disponíveis

Sender Hash
-----------
O Sender Hash é gerado pela API do PagSeguro. A busca do hash, de acordo com a documentação oficial, não deve ser feita no evento `onload` ou no `$(document).ready()` pois depende de outros fatores. O ideal seria no click de um botão, por exemplo.

```javascript
$(function(){
    $('#botao').on('click', function() {
        console.log(PagSeguroDirectPayment.getSenderHash());
    });
});
```

Notification URL
----------------
Em ambos os casos, é necessário adicionar no array que contém os dados para geração do pagamento, a sua url de notificação, para que o PagSeguro possa enviar para o seu sistema, a chave de consulta para verificação do status da transação.

```php
$params['notificationURL'] = 'http://www.meusite.com.br/pagseguro';
```

De acordo com a API do PagSeguro, procure utilizar portas comums, como a porta padrão do apache. URLs como `http://www.meusite.com:81/pagseguro` não aceitas para o envio de notificações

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
    'senderHash'                => 'Sender HASH',
    'currency'                  => 'BRL',
    'shippingType'              => 3, //Tipo de frete 1 – PAC, 2 – SEDEX, 3 - Desconhecido
    'shippingCost'              => 'Valor do frete', // Decimal, com duas casas decimais separadas por ponto (ex 1234.56) maior que 0.00 e menor ou igual a 9999999.00;
    'itemId1'                   => 'ID ou SKU do seu produto',
    'itemDescription1'          => 'Descrição do produto',
    'itemAmount1'               => 'Preço do produto', //Decimal com duas casas decimais separadas por ponto (ex1234.56) maior que 0.00 e menor ou igual a 9999999.00;
    'itemQuantity1'             => 'Qty do produto' // Um número inteiro maior ou igual a 1 e menor ou igual a 999
];

//Requisitando a API. - Laravel
$pagSeguroReturn = PagSeguro::doPayment($params);

//Requisitando a API. - Outros
$pagseguro       = new PagSeguro($config);
$pagseguroReturn = $pagseguro->doPayment($params);
```

### Requisição de Pagamentos com Cartão de Crédito
```php
$params = [
    'paymentMethod'                 => 'creditCard',
    'currency'                      => 'BRL', //Padrão, já que o PagSeguro só aceita REAL
    'senderName'                    => 'nome do cliente',
    'senderCPF'                     => 'CPF do cliente sem traço ou ponto',
    'senderAreaCode'                => 'DDD do telefone do cliente',
    'senderPhone'                   => 'Telefone do Cliente',
    'senderEmail'                   => 'email do cliente',
    'senderHash'                    => 'sender hash',
    'shippingAddressPostalCode'     => 'CEP do endereço de entrega',
    'shippingAddressStreet'         => 'Rua do endereço de entrega',
    'shippingAddressNumber'         => 'Número do endereço de entrega',
    'shippingAddressComplement'     => 'Complemento do endereço de entrega',
    'shippingAddressDistrict'       => 'Bairro do endereço de entrega',
    'shippingAddressCity'           => 'Cidade do endereço de entrega',
    'shippingAddressState'          => 'Estado do endereço de entrega', // Ex: SP
    'shippingAddressCountry'        => 'BRA', //Padrão
    'shippingType'                  => 3, //Tipo de frete 1 – PAC, 2 – SEDEX, 3 - Desconhecido
    'shippingCost'                  => 'Valor do frete',
    'creditCardToken'               => 'Token do cartão de crédito', //Consulte e página 10 do manual de integração;
    'installmentQuantity'           => 'Nº de parcelas',
    'installmentValue'              => 'Valor de cada parcela',
    'noInterestInstallmentQuantity' => 5,//Valor setado no metodo getInstallments se alterar aqui tem que alterar lá e vice versa. Consultar a página 11 do manual para detalhes.
    'creditCardHolderName'          => 'Nome do cartão de crédito',
    'creditCardHolderCPF'           => 'CPF do titular do cartão', //Sem pontos ou traços;
    'creditCardHolderBirthDate'     => 'Data de nascimento do titular do cartão', //No formato 99/99/9999
    'creditCardHolderAreaCode'      => 'DDD do telefone do titular',
    'creditCardHolderPhone'         => 'Telefone do titular',
    'billingAddressStreet'          => 'Rua do endereço de COBRANÇA',
    'billingAddressNumber'          => 'Número do endereço de COBRANÇA',
    'billingAddressComplement'      => 'Complemento do endereço de COBRANÇA',
    'billingAddressDistrict'        => 'Bairro do endereço de COBRANÇA',
    'billingAddressPostalCode'      => 'CEP do endereço de COBRANÇA',
    'billingAddressCity'            => 'Cidade do endereço de COBRANÇA',
    'billingAddressState'           => 'Estado do endereço de COBRANÇA', // Ex: SP
    'billingAddressCountry'         => 'BRA',
    'itemId1'                       => 'ID ou SKU do seu produto',
    'itemDescription1'              => 'Descrição do produto',
    'itemAmount1'                   => 'Preço do produto', //Decimal com duas casas decimais separadas por ponto (ex1234.56) maior que 0.00 e menor ou igual a 9999999.00;
    'itemQuantity1'                 => 'Qty do produto' // Um número inteiro maior ou igual a 1 e menor ou igual a 999
];

//Requisitando a API. - Laravel
$pagSeguroReturn = PagSeguro::doPayment($params);

//Requisitando a API. - Outros
$pagseguro       = new PagSeguro($config);
$pagseguroReturn = $pagseguro->doPayment($params);
```

para os dois exemplos, tinhamos apenas um produto. Caso necessite de mais de um produto, deve ser feito da seguinte maneira:
```php
$params = [
    'itemId2'          => 'ID ou SKU do seu produto',
    'itemDescription2' => 'Descrição do produto',
    'itemAmount2'      => 'Preço do produto',
    'itemQuantity2'    => 'Qtde do produto'

    'itemId3'          => 'ID ou SKU do seu produto',
    'itemDescription3' => 'Descrição do produto',
    'itemAmount3'      => 'Preço do produto',
    'itemQuantity3'    => 'Qtde do produto'
];
```

Resposta da API
---------------
Caso a requisição seja realizada com sucesso, a API do PagSeguro Retornará o seguinte:

```php
[
    "transaction" => [
        "date"             => "Data da criação da transação",
        "code"             => "Código único da transação",
        "type"             => "tipo de transação",
        "status"           => "Status da transação",
        "lastEventDate"    => "Data do último evento",
        "paymentMethod"    => [
            "type" => "Tipo de método de pagamento",
            "code" => "Código identificador do maio de pagamento"
        ],
        "paymentLink"      => "Link para pagamento (no caso do boleto)",
        "grossAmount"      => "Valor do pagamento",
        "discountAmount"   => "Valor de disconto",
        "feeAmount"        => "Taxas cobradas",
        "netAmount"        => "Valor da transação",
        "extraAmount"      => "Valor extra",
        "installmentCount" => "Número de parcelas",
        "itemCount"        => "Itens da Transação",
        "items"            => [
            "item" => [
                "id"          => "ID ou SKU do produto",
                "description" => "Descrição do produto",
                "quantity"    => "quantidade",
                "amount"      => "valor",
            ]
        ],
        "sender"           => [
            "name"  => "Nome do cliente",
            "email" => "email do cliente",
            "phone" => [
                "areaCode" => "Cod de área",
                "number"   => "telefone do cliente",
            ]
        ],
        "shipping"         => [
            "address" => [
                "street"     => "Endereço"
                "number"     => "Número"
                "complement" => "Complemento residencial"
                "district"   => "Bairro"
                "city"       => "Cidade"
                "state"      => "MG"
                "country"    => "BRA"
                "postalCode" => "CEP"
            ],
            "type"    => "Tipo de frete",
            "cost"    => "Valor do frete"
        ],
    ]
];
```
Para mais informações, consulte o manual na página 28

Caso a API retorne um erro, os erros são automaticamente convertidos para português, facilitando a troca de informações com o usuário. Os erros são apresentados em um array, como por exemplo:
```php
[
    0 => 'O nome do cliente é inválido',
    1 => 'O CEP do cliente é obrigatório'
]
```

Para mais informações sobre os erros, consulte o manual da API na página 40.