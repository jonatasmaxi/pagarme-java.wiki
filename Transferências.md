### Tópicos:

* [Criando uma nova transferência](#criando-uma-nova-transferência)
* [Obtendo dados de uma transferência criada](#obtendo-dados-de-uma-transferência-criada)
* [Obtendo uma lista de transferências](#obtendo-uma-lista-de-transferências)
* [Cancelando uma transferência](#cancelando-uma-transferência)


### Criando uma nova transferência

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**amount**|_int_|Valor, em centavos, a ser transferido para uma determinada conta bancária.|`13000`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.Transfer;

PagarMe.init("SUA_API_KEY");

Transfer transfer = new Transfer();
transfer.setAmount(10000);
transfer.save();

```

### Obtendo dados de uma transferência criada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transfer_idd**|_int_|ID da transferência desejada.|`74964`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.Transfer;

PagarMe.init("SUA_API_KEY");

Transfer transfer = new Transfer().find("74964");
```


### Obtendo uma lista de transferências


#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|page|_integer_|Paginação de resultados. Valor default: `null`.|`null`|
|count|_integer_|Quantidade de registros a retornar por página. Valor default: `null`.|`null`|

#### Exemplo

```

import java.util.Collection;

import me.pagar.model.PagarMe;
import me.pagar.model.Transfer;

PagarMe.init("SUA_API_KEY");

int count = 10;
int page = 1;
Collection<Transfer >transfers = new Transfer().findCollection(count, page);
```


### Cancelando uma transferência

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transfer**|_\me\pagar\model\Transfer_|Objeto da classe `Transfer`.|`new Transfer().find("74964");`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.Transfer;

PagarMe.init("SUA_API_KEY");

Transfer transfer = new Transfer().find("74964");
transfer.cancel();


```

