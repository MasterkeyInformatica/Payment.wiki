Toda vez que uma transação sofre uma modificação, o PagSeguro envia para seu sistema um código de notificação e o seu sistema deve realizar uma requisição, utilizando o código passado para saber como está o status de uma transação.

O PagSeguro envia para a URL definida por você uma requisição post contento em seu corpo o seguinte: `$_POST['notificationCode']`. Ao receber este código, basta chamar a biblioteca da seguinte forma:

```php
// Código de notificação enviado pelo pagseguro
$notificationCode = $_POST['notificationCode'];

// Utilizando com o Laravel
$pagSeguroReturn = PagSeguro::paymentOrderConsult($notificationCode);
$transaction     = $pagSeguroReturn['transaction'];

// Outros
$pagseguro       = new PagSeguro($config);
$pagSeguroReturn = $pagseguro->paymentOrderConsult($notificationCode);
$transaction     = $pagSeguroReturn['transaction'];
```
Agora, você tem acesso a todos os elementos da transação, como, por exemplo, se a compra foi cancelada ou se foi paga.

Abaixo uma tabela com os códigos e o seu significado

1 - Aguardando pagamento: o comprador iniciou a transação, mas até o momento o PagSeguro não recebeu nenhuma informação sobre o pagamento.

2 -Em análise: o comprador optou por pagar com um cartão de crédito e o PagSeguro está analisando o risco da transação.

3 - Paga: a transação foi paga pelo comprador e o PagSeguro já recebeu uma confirmação da instituição financeira responsável pelo processamento.

4 - Disponível: a transação foi paga e chegou ao final de seu prazo de liberação sem ter sido retornada e sem que haja nenhuma disputa aberta.

5 - Em disputa: o comprador, dentro do prazo de liberação da transação, abriu uma disputa.

6 - Devolvida: o valor da transação foi devolvido para o comprador.

7 - Cancelada: a transação foi cancelada sem ter sido finalizada.