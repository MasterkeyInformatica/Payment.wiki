O token de seção é muito importante, pois sem ele, não é possível gerar pagamentos na API.

### Projetos Laravel
No Laravel, foi definido uma _facade_ e um _Service Provider_ para ajudar no desenvolvimento e prover uma interface estática para a chamada dos métodos. Como o arquivo de configuração foi copiado para o diretório config, o _Service Provider_ já faz o carregamento das configurações.

No seu arquivo de view basta fazer o seguinte:
```html
<script type="text/javascript" src="{{ PagSeguro::getPagSeguroData()->getJavascriptURL() }}"></script>
<script type="text/javascript">
    PagSeguroDirectPayment.setSessionId('{{ PagSeguro::printSessionId() }}');
</script>
```
Neste ponto você já está apto a realizar pagamentos.

### Outros projetos
Para outros projetos, é necessário instanciar o objeto PagSeguro contendo as configurações setadas no arquivo `pagseguro.php`

```php
use Masterkey\Payment\Pagseguro\PagSeguro;

$config = require 'caminho/para/o/config/pagseguro.php';

$pagseguro = new PagSeguro($config);

// Recebe a url do javascript pagseguro e a seção
$javascript = $pagseguro->getPagSeguroData()->getJavascriptURL();
$secao      = $pagseguro->getSessionId();
```

Feito isso, basta imprimir os valores no html
```html
<script type="text/javascript" src="<?php echo $javascript ?>"></script>
<script type="text/javascript">
    PagSeguroDirectPayment.setSessionId('<?php echo $secao ?>');
</script>
```