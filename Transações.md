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
|**card**|_\Model\Card|Objeto da classe `Card`.|`new Card()`|
|**customer**|_Model\Customer_|Objeto da classe `Customer`.|`new Customer()`|
|installments|_int_|Quantidade de parcelas. Valor default: `1`.|`1`|
|capture|_boolean_|Identificador de captura na transação. Ver mais detalhes [na documentação de nossa API](https://docs.pagar.me/api/#criando-uma-transacao). Valor default: `true`.|`true`|
|postBackUrl|_string_|Endpoint do seu sistema que receberá informações a cada atualização da transação.|`http://requestb.in/pkt7pgpk`|
|metadata|_array_|Você pode passar dados adicionais na criação da transação para posteriormente filtrar estas na nossa dashboard. Valor default: `null`|`['idProduto' => 13933139]`|

#### Exemplo

##### versão 2013-03-13 e 2017-07-17
```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

Transaction transaction = new Transaction();

transaction.Amount = 100;
transaction.Card = new Card() { 
    Id = "card_ci6l9fx8f0042rt16rtb477gj"
};
transaction.Customer = new Customer () {
    Name = "Aardvark Silva",
    Email = "aardvark.silva@pagar.me",
    DocumentNumber = "18152564000105",
    Address = new Address () {
        Street = "Avenida Brigadeiro Faria Lima",
        StreetNumber = "123",
        Neighborhood = "Jardim Paulistano",
        Zipcode = "01451001"
    },

    Phone = new Phone () {
        Ddi = "55",
        Ddd = "11",
        Number = "23456789"
    }
};
transaction.PostbackUrl = "http://requestb.in/pkt7pgpk";
transaction.Metadata["idProduto"] = "13933139";

transaction.Save();
```

#####  versão 2017-08-28
|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**external_id**|_String_|ID do Cliente em sua plataforma |`4540`|
|**type**|_CustomerType_|Tipo do cliente (Pessoa física: Individual, pessoa jurídica: Corportation) |`Customer.Type.INDIVIDUAL`|
|**country**|_String_|País do cliente |'br'| 
|**documents**|_Documents[]_|Conjunto de documentos do cliente.|`documents[{number:11111111111,type:cpf"}]`|
|**phone_numbers**|_string[]_|Informações referentes ao telefone do cliente |`phone_numbers:["+5511999999999"]`|
|**billing**| Model/Billing| Informações referentes ao endereço de cobrança do cliente | ` new Billing();`|
|**shipping**|Model/Shipping|Informações referentes ao endereço de entrega do cliente | `new Shipping();`
```
using System;
using PagarMe;

PagarMeService.DefaultApiKey = "API_KEY";
PagarMeService.DefaultEncryptionKey = "ENCRYPTION_KEY";

Transaction transaction = new Transaction();

transaction.Amount = 2100;
transaction.Card = new Card
{
  Id = "card_cj95mc28g0038cy6ewbwtwwx2"
};

transaction.Customer = new Customer
{
  ExternalId = "#3311",
  Name = "Rick",
  Type = CustomerType.Individual,
  Country = "br",
  Email = "rick@morty.com",
  Documents = new[]
  {
    new Document{
      Type = DocumentType.Cpf,
      Number = "11111111111"
    },
    new Document{
      Type = DocumentType.Cnpj,
      Number = "83134932000154"
    }
  },
  PhoneNumbers = new string[]
  {
    "+5511982738291",
    "+5511829378291"
  },
  Birthday = new DateTime(1991, 12, 12).ToString("yyyy-MM-dd")
};

transaction.Billing = new Billing 
{
  Name = "Morty",
  Address = new Address()
  {
    Country = "br",
    State = "sp",
    City = "Cotia",
    Neighborhood = "Rio Cotia",
    Street = "Rua Matrix",
    StreetNumber = "213",
    Zipcode = "04250000"
  }
};

var Today = DateTime.Now;

transaction.Shipping = new Shipping 
{ 
  Name = "Rick",
  Fee = 100,
  DeliveryDate = Today.AddDays(4).ToString("yyyy-MM-dd"),
  Expedited = false,
  Address = new Address()
  {
    Country = "br",
    State = "sp",
    City = "Cotia",
    Neighborhood = "Rio Cotia",
    Street = "Rua Matrix",
    StreetNumber = "213",
    Zipcode = "04250000"
  }
};

transaction.Item = new[]
{
  new Item()
  {
    Id = "1",
    Title = "Little Car",
    Quantity = 1,
    Tangible = true,
    UnitPrice = 1000
  },
  new Item()
  {
    Id = "2",
    Title = "Baby Crib",
    Quantity = 1,
    Tangible = true,
    UnitPrice = 1000
  }
};

transaction.Save();
```


### Capturar uma transação

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transaction**|_Model\Transaction|Objeto da classe `Transaction`|`new Transaction()`|
|**amount**|int|valor inteiro em centavos que indica o valor que será capturado`|`int amount = 1000`|
|**id**|int|id de uma transação autorizada |`int id = 32957400`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var transaction = PagarMeService.GetDefaultService().Transactions.Find("32957400");

transaction.Capture(1000);

```

### Reembolso de cartão de crédito

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transaction**|_Model\Transaction|Objeto da classe `Transaction`|`new Transaction()`|
|amount|_integer_|Valor a ser reembolsado (ver mais detalhes [na documentação de nossa API](https://docs.pagar.me/api/#estorno-parcial-de-uma-transacao)). Deve ser passado em centavos. Valor default: `null`.|`1000`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var transaction = PagarMeService.GetDefaultService().Transactions.Find("1627830");

transaction.Refund();
```


***
## Boleto

### Transação de boleto

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**amount**|_int_|Valor a ser cobrado. Deve ser passado em centavos.|`int amount = 1000`|
|**customer**|_Model\Customer_|Objeto da classe `Customer`.|`new Customer()`|
|installments|_int_|Quantidade de parcelas. Valor default: `1`.|`1`|
|capture|_boolean_|Identificador de captura na transação. Ver mais detalhes [na documentação de nossa API](https://docs.pagar.me/api/#criando-uma-transacao). Valor default: `true`.|`true`|
|postBackUrl|_string_|Endpoint do seu sistema que receberá informações a cada atualização da transação.|`http://requestb.in/pkt7pgpk`|
|metadata|_array_|Você pode passar dados adicionais na criação da transação para posteriormente filtrar estas na nossa dashboard. Valor default: `null`|`['idProduto' => 13933139]`|

#### Exemplo

##### versão 2013-03-13 e 2017-07-17
```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

Transaction transaction = new Transaction();

transaction.Amount = 1000;
transaction.PaymentMethod = PaymentMethod.Boleto;
transaction.PostbackUrl = "http://requestb.in/pkt7pgpk";
transaction.Customer = new Customer () {
    Name = "Aardvark Silva",
    DocumentNumber = "18152564000105",
};

transaction.Save();
```

#####  versão 2017-08-28
|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**external_id**|_string_|ID do Cliente em sua plataforma |`4540`|
|**type**|_CustomerType_|Tipo do cliente (Pessoa física: Individual, pessoa jurídica: Corportation) |`Customer.Type.INDIVIDUAL`|
|**country**|_String_|País do cliente |'br'| 
|**documents**|_Documents[]_|Conjunto de documentos do cliente.|`documents[{number:11111111111,type:cpf"}]`|
|**phone_numbers**|_string[]_|Informações referentes ao telefone do cliente |`phone_numbers:["+5511999999999"]`|
|**birthday**|string | Informações referentes a data de nascimento do cliente | ` new DateTime(1991, 12, 12).ToString("yyyy-MM-dd")`|

```
using System;
using System.Collections.Generic;
using System.Linq;
using PagarMe;
using Newtonsoft.Json;
using PagarMe.Model;

PagarMeService.DefaultApiKey = "SUA_CHAVE_DE_API";
PagarMeService.DefaultEncryptionKey = "SUA_CHAVE_DE_CRIPTOGRAFIA";

Transaction transaction = new Transaction();

transaction.Amount = 2100;
transaction.Card = new Card
{
  Id = "card_cj95mc28g0038cy6ewbwtwwx2"
};

transaction.Customer = new Customer
{
  ExternalId = "#3311",
  Name = "Rick",
  Type = CustomerType.Individual,
  Country = "br",
  Email = "rick@morty.com",
  Documents = new[]
  {
    new Document{
      Type = DocumentType.Cpf,
      Number = "11111111111"
    },
    new Document{
      Type = DocumentType.Cnpj,
      Number = "83134932000154"
    }
  },
  PhoneNumbers = new string[]
  {
    "+5511982738291",
    "+5511829378291"
  },
  Birthday = new DateTime(1991, 12, 12).ToString("yyyy-MM-dd")
};

transaction.Save();
```

### Reembolso de boleto

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transaction**|_Model\Transaction|Objeto da classe `Transaction`|`new Transaction()`|
|bank_account|_Model\BankAccount_|Conta Bancária que receberá o valor do estorno|`BankAccount account = new BankAccount();`|

```
       TBD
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
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var transaction = PagarMeService.GetDefaultService().Transactions.FindAll(new Transaction());

```


### Obter uma transação realizada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**id**|_int_|ID da transação previamente criada.|`32940119`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var transaction = PagarMeService.GetDefaultService().Transactions.Find("32940119");
```



