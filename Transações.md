### Tópicos:

* [Cartão de crédito](#cartão-de-crédito)
    * [Transação de cartão de crédito](#transação-de-cartão-de-crédito)
    * [Capturar uma transação](#capturar-uma-transação)
    * [Reembolso de cartão de crédito](#reembolso-de-cartão-de-crédito)
* [Boleto](#boleto)
    * [Reembolso de boleto](#reembolso-de-boleto)
    * [Transação de boleto](#transação-de-boleto)
    * [Pagamento de boleto](#pagamento-de-boleto)
* [Obter lista de transações](#obter-lista-de-transações)
* [Obter uma transação realizada](#obter-uma-transação-realizada)
* [Obter todos os eventos de uma transação](#obter-todos-os-eventos-de-uma-transação)
* [Personalizar fatura do portador (soft_descriptor)](#personalizar-fatura-do-portador-soft_descriptor)

***

## Cartão de Crédito

### Transação de cartão de crédito

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**amount**|_integer_|Valor a ser cobrado. Deve ser passado em centavos.|`1000`|
|**card**|_\PagarMe\Sdk\Card\Card_|Objeto da classe `\PagarMe\Sdk\Card\Card`.|`new \PagarMe\Sdk\Card\Card`|
|**customer**|_\PagarMe\Sdk\Customer\Customer_|Objeto da classe `\PagarMe\Sdk\Customer\Customer`.|`\PagarMe\Sdk\Customer\Customer`|
|installments|_integer_|Quantidade de parcelas. Valor default: `1`.|`1`|
|capture|_boolean_|Identificador de captura na transação. Ver mais detalhes [na documentação de nossa API](https://docs.pagar.me/api/#criando-uma-transacao). Valor default: `true`.|`true`|
|postBackUrl|_string_|Endpoint do seu sistema que receberá informações a cada atualização da transação.|`http://requestb.in/pkt7pgpk`|
|metadata|_array_|Você pode passar dados adicionais na criação da transação para posteriormente filtrar estas na nossa dashboard. Valor default: `null`|`['idProduto' => 13933139]`|

#### Exemplo

```php

/** @var $transaction \PagarMe\Sdk\Transaction\CreditCardTransaction */
$transaction = $pagarMe->transaction()->creditCardTransaction(
    1000,
    /** @var $card \PagarMe\Sdk\Card\Card */
    $card,
    /** @var $customer \PagarMe\Sdk\Customer\Customer */
    $customer,
    1,
    true,
    'http://requestb.in/pkt7pgpk',
    ['idProduto' => 13933139]
);

```


### Capturar uma transação

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transaction**|_\PagarMe\Sdk\Transaction\CreditCardTransaction_|Objeto da classe `\PagarMe\Sdk\Transaction\CreditCardTransaction`|`new \PagarMe\Sdk\Transaction\CreditCardTransaction`|

#### Exemplo

```php

/** @var $transaction \PagarMe\Sdk\Transaction\CreditCardTransaction */
$transaction = $pagarMe->transaction()->capture(
    /** @var $authorizedTransaction \PagarMe\Sdk\Transaction\CreditCardTransaction */
    $authorizedTransaction
);

```

### Reembolso de cartão de crédito

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transaction**|_\me\pagar\model\Transaction|Objeto da classe `Transaction`|`new Transaction()`|
|amount|_integer_|Valor a ser reembolsado (ver mais detalhes [na documentação de nossa API](https://docs.pagar.me/api/#estorno-parcial-de-uma-transacao)). Deve ser passado em centavos. Valor default: `null`.|`1000`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Transaction;
import me.pagar.model.Transaction.PaymentMethod;

PagarMe.init("SUA_API_KEY");

Transaction tx = new Transaction().find(1627830);
int amount = 1000;
tx.refund(amount);

```


***
