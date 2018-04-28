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
|**amount**|_int_|Valor a ser cobrado. Deve ser passado em centavos.|`int amount = 1000`|
|**card**|_\me\pagar\model\Card_|Objeto da classe `Card`.|`new Card()`|
|**customer**|_me\pagar\model\Customer_|Objeto da classe `Customer`.|`new Customer()`|
|installments|_int_|Quantidade de parcelas. Valor default: `1`.|`1`|
|capture|_boolean_|Identificador de captura na transação. Ver mais detalhes [na documentação de nossa API](https://docs.pagar.me/api/#criando-uma-transacao). Valor default: `true`.|`true`|
|postBackUrl|_string_|Endpoint do seu sistema que receberá informações a cada atualização da transação.|`http://requestb.in/pkt7pgpk`|
|metadata|_array_|Você pode passar dados adicionais na criação da transação para posteriormente filtrar estas na nossa dashboard. Valor default: `null`|`['idProduto' => 13933139]`|

#### Exemplo

##### versão 2013-03-13 e 2017-07-17
```
import java.util.HashMap;
import java.util.Map;

import me.pagar.model.Address;
import me.pagar.model.Customer;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Phone;
import me.pagar.model.Transaction;
import me.pagar.model.Transaction.PaymentMethod;

PagarMe.init("SUA_API_KEY");

Phone phone = new Phone();
phone.setDdd("11");
phone.setDdi("55");
phone.setNumber("99999999");

String street = "Avenida Brigadeiro Faria Lima";
String streetNumber = "1811";
String neighborhood = "Jardim Paulistano";
String zipcode = "01451001";
Address address = new Address(street, streetNumber, neighborhood, zipcode);

String name = "Aardvark Silva";
String email = "aardvark.silva@pagar.me";
String documentNumber = "18152564000105";
Customer customer = new Customer(name, email);
customer.setAddress(address);
customer.setPhone(phone);
customer.setDocumentNumber(documentNumber);

Map<String, Object> metadata = new HashMap<String, Object>();
metadata.put("IdProduto", 13933139);

Transaction tx = new Transaction();
tx.setCustomer(customer);
tx.setAmount(100);
tx.setCardId("card_ci6l9fx8f0042rt16rtb477gj");
tx.setPaymentMethod(PaymentMethod.CREDIT_CARD);
tx.setMetadata(metadata);
tx.setPostbackUrl("http://requestb.in/pkt7pgpk");
tx.save();
```

#####  versão 2017-08-28
```
import java.util.ArrayList;
import java.util.Collection;
import me.pagar.model.Address;
import me.pagar.model.Billing;
import me.pagar.model.Customer;
import me.pagar.model.Document;
import me.pagar.model.Item;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Shipping;
import me.pagar.model.Transaction;

Transaction transaction = new Transaction();
Customer customer = new Customer();
customer.setType(Customer.Type.INDIVIDUAL);
customer.setExternalId("1001");
customer.setName("Phineas Flynn");
customer.setBirthday("1999-07-09");
customer.setEmail("phineas@threestatearea.com");
customer.setCountry("br");

Collection<Document> documents = new ArrayList();
Document document = new Document();
document.setType(Document.Type.CPF);
document.setNumber("77551442758");
documents.add(document);
customer.setDocuments(documents);

Collection<String> phones = new ArrayList();
phones.add("+5511982657575");
customer.setPhoneNumbers(phones);

Billing billing = new Billing(); 
billing.setName("Phineas Flynn");
Address address  = new Address(); 
address.setCity("Santo Andre");
address.setCountry("br");
address.setState("sp");
address.setNeighborhood("Parque Miami");
address.setStreet("Rua Rio Jari");
address.setZipcode("09133180");
address.setStreetNumber("7");
billing.setAddress(address);

Shipping shipping = new Shipping();
shipping.setAddress(address);
shipping.setName("Phineas Flynn");
shipping.setFee(3200);

Collection<Item> items = new ArrayList();
Item item = new Item(); 
item.setId("OX890");
item.setQuantity(12);
item.setTangible(Boolean.TRUE);
item.setTitle("Rockets");
item.setUnitPrice(120);

transaction.setShipping(shipping);
transaction.setBilling(billing);
transaction.setItems(items);
transaction.setPaymentMethod(Transaction.PaymentMethod.CREDIT_CARD);
transaction.setAmount(4640);
transaction.setCardHolderName("Phineas Flynn");
transaction.setCardNumber("4242424242424242");
transaction.setCardCvv("909");
transaction.setCardExpirationDate("1119"); 
transaction.setCustomer(customer);
transaction.save();

```


### Capturar uma transação

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transaction**|_\me\pagar\model\Transaction|Objeto da classe `Transaction`|`new Transaction()`|
|**amount**|int|valor inteiro em centavos que indica o valor que será capturado`|`int amount = 1000`|
|**id**|int|id de uma transação autorizada |`int id = 32957400`|

#### Exemplo

```

import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Transaction;

PagarMe.init("SUA_API_KEY");

Transaction tx = new Transaction().find(ID_DA_TRANSACAO);

tx.capture(VALOR_A_SER_CAPTURADO);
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

### Obter lista de transações

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|page|_integer_|Paginação de resultados. Valor default: `null`.|`null`|
|count|_integer_|Quantidade de registros a retornar por página. Valor default: `null`.|`null`|

#### Exemplo

```php

/** @var $transactionList array */
$transactionList = $pagarMe->transaction()->getList();

```


### Obter uma transação realizada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transactionId**|_integer_|ID da transação previamente criada.|`194351`|

#### Exemplo

```php

/** @var $transaction \PagarMe\Sdk\Transaction\BoletoTransaction|\PagarMe\Sdk\Transaction\CreditCardTransaction */
$transaction = $pagarMe->transaction()->get(194351);

```


### Obter todos os eventos de uma transação

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transaction**|_\PagarMe\Sdk\Transaction\AbstractTransaction_|Objeto de classe que extenda `\PagarMe\Sdk\Transaction\AbstractTransaction`|`new \PagarMe\Sdk\Transaction\BoletoTransaction`|

#### Exemplo

```php

/** @var $transaction \PagarMe\Sdk\Transaction\BoletoTransaction|\PagarMe\Sdk\Transaction\CreditCardTransaction */
$transaction = $pagarMe->plan()->get(194351);

/** @var $transactionEvents array */
$transactionEvents = $pagarMe->transaction()->events($transaction);

```

### Personalizar fatura do portador (soft_descriptor)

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
|extraAttributes|_array_|Parâmetros avançados de transação como o soft_descriptor. Valor default `[]`|['softDescriptor' => 'Minha loja']|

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
    ['softDescriptor => 'Nome da minha loja']
);

```
