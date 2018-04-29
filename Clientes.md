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
|bornAt|_string_|Data de nascimento do cliente, no formato DDMMAAAA. Valor default: `null`.|`15021994`|
|gender|_string_|Gênero do cliente. Valor default: `null`.|`M` ou `F`|

#### Exemplo

##### Versão 2017-08-28
```

```

##### Versão 2017-07-17 ou 2013-03-13
```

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
