### Tópicos:

* [Criando um novo cliente](#criando-um-novo-cliente)
* [Obtendo dados de um cliente cadastrado](#obtendo-dados-de-um-cliente-cadastrado)
* [Listando clientes cadastrados](#listando-clientes-cadastrados)

### Criando um novo cliente

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**name**|_String_|Nome ou razão social do comprador.|`John Dove`|
|**email**|_String_|E-mail do comprado.|`john@site.com`|
|**documentNumber**|_String_|Número do CPF ou CNPJ do cliente.|`09130141095`|
|**address**|_\me\pagar\model\Address_|Objeto da classe `Address`.|`new Address()`|
|**phone**|_me\pagar\model\Phone_|Objeto da classe `Phone`.|`new Phone()`|
|gender|_string_|Gênero do cliente. Valor default: `null`.|`M` ou `F`|

#### Exemplo

##### Versão 2017-08-28
|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**external_id**|_String_|ID do Cliente em sua plataforma |`4540`|
|**type**|_Customer.Type_|Tipo do cliente (Pessoa física: Individual, pessoa jurídica: Corportation) |`Customer.Type.INDIVIDUAL`|
|**country**|_String_|País do cliente |'br'| 
|**documents**|_Collection<Documents>_|Conjunto de documentos do cliente.|`documents[{number:11111111111,type:cpf"}]`|
|**phone_numbers**|_Collection<String>_|Informações referentes ao telefone do cliente |`phone_numbers:["+5511999999999"]`|

```
        PagarMe.init("SUA_API_KEY");
        Customer customer = new Customer();
        customer.setName("Phyneas Flyynn");
        customer.setExternalId("4540");
        customer.setType(Customer.Type.INDIVIDUAL);
        customer.setCountry("br");
        customer.setEmail("maximianojonatas@gmail.com");
        ArrayList<String> phone_numbers = new ArrayList();
        phone_numbers.add("+5511999999999");
        customer.setPhoneNumbers(phone_numbers);
        Document document = new Document();
        document.setNumber("11111111111");
        document.setType(Document.Type.CPF);
        ArrayList<Document> documents = new ArrayList();
        documents.add(document);
        customer.setDocuments(documents);
        customer.save();

```

##### Versão 2017-07-17 ou 2013-03-13
```
        PagarMe.init("SUA_API_KEY");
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
```

### Obtendo dados de um cliente cadastrado

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**customer_id**|_int_|ID de um cliente já cadastrado.|`11222`|

#### Exemplo

```
import java.util.Collection;

import me.pagar.model.Customer;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;

PagarMe.init("SUA_API_KEY");

Customer customer = new Customer().find(12345);

```


### Listando clientes cadastrados


#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|page|_int_|Paginação de resultados. Valor default: `null`.|`null`|
|count|_int_|Quantidade de registros a retornar por página. Valor default: `null`.|`null`|

#### Exemplo

```
import java.util.Collection;

import me.pagar.model.Customer;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;

PagarMe.init("SUA_API_KEY");

Integer count = 10;
Integer page = 1;
Collection<Customer> customers = new Customer().findCollection(count, page);

```
