### Tópicos:

* [Criando uma assinatura de cartão de crédito](#criando-uma-assinatura-de-cartão-de-crédito)
* [Criando uma assinatura de boleto](#criando-uma-assinatura-de-boleto)
* [Obter uma assinatura cadastrada](#obter-uma-assinatura-cadastrada)
* [Listando assinaturas cadastradas](#listando-assinaturas-cadastradas)
* [Atualizando uma assinatura](#atualizando-uma-assinatura)
* [Cancelando uma assinatura](#cancelando-uma-assinatura)
* [Transações em uma assinatura](#transações-em-uma-assinatura)

### Criando uma assinatura de cartão de crédito

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**plan**|_\me\pagar\model\Plan_|Objeto da classe `Plan`.|`new Plan()`|
|**card**|_\me\pagar\model\Card_|Objeto da classe `Card`.|`new Card()`|
|**customer**|_\me\pagar\model\Customer_|Objeto da classe `Customer()`.|`new Customer()`|
|postbackUrl|_String_|URL onde nosso sistema irá enviar requisições informando a cada alteração de status da assinatura em questão. Valor default: `null`.|`http://requestb.in/zyn5obzy`|
|metadata|_array_|Você pode passar dados adicionais na criação da transação para posteriormente filtrar estas na nossa dashboard. Valor default: `null`.|`['idProduto' => 13933139]`|

#### Exemplo

```
import me.pagar.model.Customer;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Subscription;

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

Card card = new Card();
card.setNumber("4901720080344448");
card.setHolderName("Jose da Silva");
card.setExpiresAt("1219");
card.setCvv(122);
card.save();

Subscription subscription = new Subscription();
subscription.setCreditCardSubscriptionWithCardId("122539", card.getId(), customer);
subscription.save();

```

**OBS:** Para criar uma nova assinatura utilizando apenas o `card_hash` é necessário a criação de um cartão passando um array onde conste o `card_hash` (veja o exemplo abaixo) e utilizar esse cartão na criação da Assinatura conforme exemplo anterior:

### Criando uma assinatura de boleto

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**plan**|_\me\pagar\model\Plan_|Objeto da classe `Plan`.|`new Plan()`|
|**customer**|_\me\pagar\model\Customer_|Objeto da classe `Customer()`.|`new Customer()`|
|postbackUrl|_String_|URL onde nosso sistema irá enviar requisições informando a cada alteração de status da assinatura em questão. Valor default: `null`.|`http://requestb.in/zyn5obzy`|
#### Exemplo

```
        PagarMe.init("SUA_API_KEY");
        Subscription sub = new Subscription();
        Plan plan = new Plan();
        Integer amount = 15000;
        Integer days = 30;
        String name = "The Pro Plan - Platinum  - Best Ever";
        plan.setCreationParameters(amount, days, name);
        plan.save();
        Customer customer = new Customer();
        customer.setName("Phyneas Flyynn");
        customer.setEmail("maximianojonatas@gmail.com");
        customer.setDocumentNumber("11111111111");
        Address address = new Address();        
        address.setCity("Sao Paulo");
        address.setComplementary("10 andar");
        address.setNeighborhood("Vila Olimpia");
        address.setState("SP");
        address.setStreet("Rua Fidencio Ramos");
        address.setStreetNumber("308");
        address.setZipcode(("04551010"));
        customer.setAddress(address);
        Phone phone = new Phone();
        phone.setDdd("11");
        phone.setNumber("999999999");
        customer.setPhone(phone);
        customer.setGender("M");
        customer.save();
        sub.setPostbackUrl("URL DE POSTBACK");
        sub.setBoletoSubscription(plan.getId(), customer);
```

### Obter uma assinatura cadastrada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**subscriptionId**|_int_|Id da assinatura.|`60997`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Subscription;

PagarMe.init("SUA_API_KEY");

Subscription subscription = new Subscription().find("205881");
```


### Listando assinaturas cadastradas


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
import me.pagar.model.Subscription;

PagarMe.init("SUA_API_KEY");

Integer count = 10;
Integer page = 1;
Collection<Subscription> subs = new Subscription().findCollection(count, page);
```



### Atualizando uma assinatura

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**subscription**|_\me\pagar\model\Subscription_|Objeto da classe `Subscription`.|`new Subscription()`|


#### Exemplo

```
 PagarMe.init("ak_test_PtuVPnBt7qxHN0b6ezePmfeWNqqIEd");
 Subscription sub = new Subscription().find("ID_DA_ASSINATURA);
/* Caso não deseje atualizar uma das informações, passe o valor 'null' */
 sub.setUpdatableParameters(CARD_ID, CARD_HASH, "ID_DO_PLANO");

```

### Cancelando uma assinatura

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**subscription**|_\me\pagar\model\Subscription_|Objeto da classe `Subscription`.|`new Subscription()`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Subscription;

PagarMe.init("SUA_API_KEY");

Subscription subscription = new Subscription().find("205880");
subscription.cancel();

```

### Transações em uma assinatura


#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**subscription**|_\me\pagar\model\Subscription_|Objeto da classe `Subscription`.|`new Subscription()`|

#### Exemplo

```

import java.util.Collection;

import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Subscription;
import me.pagar.model.Transaction;

PagarMe.init("SUA_API_KEY");

Collection<Transaction> txs = new Subscription().find("205840").transactions();

```