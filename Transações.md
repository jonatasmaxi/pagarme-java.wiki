### Tópicos:

* [Cartão de crédito](#cartão-de-crédito)
    * [Transação de cartão de crédito](#transação-de-cartão-de-crédito)
    * [Capturar uma transação](#capturar-uma-transação)
    * [Reembolso de cartão de crédito](#reembolso-de-cartão-de-crédito)
* [Boleto](#boleto)
    * [Transação de boleto](#transação-de-boleto)
    * [Reembolso de boleto](#reembolso-de-boleto)
* [Obter lista de transações](#obter-lista-de-transações)
* [Obter uma transação realizada](#obter-uma-transação-realizada)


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
|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**external_id**|_String_|ID do Cliente em sua plataforma |`4540`|
|**type**|_Customer.Type_|Tipo do cliente (Pessoa física: Individual, pessoa jurídica: Corportation) |`Customer.Type.INDIVIDUAL`|
|**country**|_String_|País do cliente |'br'| 
|**documents**|_Collection<Documents>_|Conjunto de documentos do cliente.|`documents[{number:11111111111,type:cpf"}]`|
|**phone_numbers**|_Collection<String>_|Informações referentes ao telefone do cliente |`phone_numbers:["+5511999999999"]`|
|**billing**| me.pagar.model.Billing| Informações referentes ao endereço de cobrança do cliente | `Billing billing = new Billing();`|
|**shipping**|me.pagar.model.Shipping|Informações referentes ao endereço de entrega do cliente | `Shipping shipping = new Shipping();`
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
## Boleto

### Transação de boleto

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**amount**|_int_|Valor a ser cobrado. Deve ser passado em centavos.|`int amount = 1000`|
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
tx.setPaymentMethod(PaymentMethod.BOLETO);
tx.setMetadata(metadata);
tx.setPostbackUrl("http://requestb.in/pkt7pgpk");
tx.save();
```

#####  versão 2017-08-28
|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**external_id**|_String_|ID do Cliente em sua plataforma |`4540`|
|**type**|_Customer.Type_|Tipo do cliente (Pessoa física: Individual, pessoa jurídica: Corportation) |`Customer.Type.INDIVIDUAL`|
|**country**|_String_|País do cliente |'br'| 
|**documents**|_Collection<Documents>_|Conjunto de documentos do cliente.|`documents[{number:11111111111,type:cpf"}]`|
|**phone_numbers**|_Collection<String>_|Informações referentes ao telefone do cliente |`phone_numbers:["+5511999999999"]`|
|**billing**| me.pagar.model.Billing| Informações referentes ao endereço de cobrança do cliente | `Billing billing = new Billing();`|
|**shipping**|me.pagar.model.Shipping|Informações referentes ao endereço de entrega do cliente | `Shipping shipping = new Shipping();`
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
transaction.setPaymentMethod(Transaction.PaymentMethod.BOLETO);
transaction.setCustomer(customer);
transaction.save();

```

### Reembolso de boleto

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transaction**|_\me\pagar\model\Transaction|Objeto da classe `Transaction`|`new Transaction()`|
|bank_account|_BankAccount_|Conta Bancária que receberá o valor do estorno|`BankAccount account = new BankAccount();`|

```
        PagarMe.init("SUA_API_KEY");
        Transaction trx = new Transaction().find("3354621");
        BankAccount account = new BankAccount();
        account.setAgencia("0192");
        account.setAgenciaDv("0");
        account.setConta("03245");
        account.setContaDv("0");
        account.setBankCode("341");
        account.setDocumentNumber("26268738888");
        account.setLegalName("API BANK ACCOUNT");
        account.save();
        trx.refund(account);

```

### Obter lista de transações

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|page|_int_|Paginação de resultados. Valor default: `null`.|`null`|
|count|_int_|Quantidade de registros a retornar por página. Valor default: `null`.|`null`|

#### Exemplo

```
import java.util.Collection;

import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Transaction;

PagarMe.init("SUA_API_KEY");

int count = 10;
int page = 1;

Collection<Transaction> txs = new Transaction().findCollection(count, page);

```


### Obter uma transação realizada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**id**|_int_|ID da transação previamente criada.|`32940119`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Transaction;

PagarMe.init("SUA_API_KEY");

int id = 32940119;
Transaction tx = new Transaction().find(id);
```



