### Tópicos:

* [Criando um novo cliente](#criando-um-novo-cliente)
* [Obtendo dados de um cliente cadastrado](#obtendo-dados-de-um-cliente-cadastrado)
* [Listando clientes cadastrados](#listando-clientes-cadastrados)

### Criando um novo cliente

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**name**|_string_|Nome ou razão social do comprador.|`John Dove`|
|**email**|_string_|E-mail do comprado.|`john@site.com`|
|**documentNumber**|_string_|Número do CPF ou CNPJ do cliente.|`09130141095`|
|**address**|_\PagarMe\Sdk\Customer\Address_|Objeto da classe `\PagarMe\Sdk\Customer\Address`.|`new \PagarMe\Sdk\Customer\Address`|
|**phone**|_\PagarMe\Sdk\Customer\Phone_|Objeto da classe `\PagarMe\Sdk\Customer\Phone`.|`new \PagarMe\Sdk\Customer\Phone`|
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
|page|_integer_|Paginação de resultados. Valor default: `null`.|`null`|
|count|_integer_|Quantidade de registros a retornar por página. Valor default: `null`.|`null`|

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
