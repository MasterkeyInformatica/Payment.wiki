Adicionando ao Projeto
----------------------

Para adicionar ao seu projeto, faça o download do Zip ou utilize o composer:
```sh
$ composer require masterkey/payment
```

### Projetos em Laravel
Caso utilize Laravel 5, adicione o *Service Provider* e a *Facade* em `config/app.php`
```php
'providers' => [
  // Outros providers acima
  Masterkey\Payment\Pagseguro\PagseguroServiceProvider::class
],
'aliases' => [
  // Outras aliases acima
  'PagSeguro' => Masterkey\Payment\Pagseguro\Facades\PagSeguro::class,
]
```

Após isto, basta rodar `php artisan vendor:publish` para copiar o arquivo de configuração `pagseguro.php` para o diretório `config`.

### Outros projetos
Para outros projetos, você deve adicionar o autoload do composer no seu projeto e então adicionar o namespace do Payment:
```php
require_once 'vendor/autoload.php';

use Masterkey\Payment\Pagseguro\PagSeguro;
```
