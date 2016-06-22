O arquivo de configuração do projeto é o `pagseguro.php` e está localizado no diretório `config`. Este arquivo possui as configurações necessárias para o bom funcionamento do projeto. o arquivo retorna um array e é apresentado da seguinte forma:

```php
return [
    // Indica se o sistema estará rodando em modo de sandbox ou modo de produção
    'sandbox'   =>  true,

    /*
     |--------------------------------------------------------------------------
     | Dados para ambiente de testes (Sandbox)
     |--------------------------------------------------------------------------
     |
     | Quando sua aplicação estiver com o modo Sandbox ativo,
     | o package irá usar automaticamente as configurações setadas no array abaixo.
     |
     */
    'sandboxData'   =>  [
        'credentials'   =>   [
            'email'       =>  'seu-email',
            'token'       =>  'seu-token',
        ],

        // URL's da API em sandbox
        'sessionURL'        => "https://ws.sandbox.pagseguro.uol.com.br/v2/sessions",
        'transactionsURL'   => "https://ws.sandbox.pagseguro.uol.com.br/v2/transactions",
        'javascriptURL'     => "https://stc.sandbox.pagseguro.uol.com.br/pagseguro/api/v2/checkout/pagseguro.directpayment.js",
        'notificationURL'   => 'https://ws.sandbox.pagseguro.uol.com.br/v2/transactions/notifications/'
    ],


    /*
     |--------------------------------------------------------------------------
     | Dados para ambiente de produção (Production)
     |--------------------------------------------------------------------------
     |
     | Quando sua aplicação estiver com o modo Sandbox inativo (false),
     | o package irá usar automaticamente as configurações setadas no array abaixo.
     |
     */
    'productionData'    =>  [
        'credentials'   =>   [
            'email'     =>  'seu-email',
            'token'     =>  'seu-token',
        ],

        // URL's da api em produção
        'sessionURL'      => "https://ws.pagseguro.uol.com.br/v2/sessions",
        'transactionsURL' => "https://ws.pagseguro.uol.com.br/v2/transactions",
        'javascriptURL'   => "https://stc.pagseguro.uol.com.br/pagseguro/api/v2/checkout/pagseguro.directpayment.js",
        'notificationURL' => 'https://ws.pagseguro.uol.com.br/v2/transactions/notifications/'
    ]
];
```

É válido lembrar que, o e-mail cadastrado é sempre o mesmo nas credenciais, mas o token gerado para a API em produção e em sandbox são diferentes.

Para projetos não Laravel, copie este arquivo para um local seguro, pois, se a versão deste sistema mudar, você poderá perder suas configurações atuais