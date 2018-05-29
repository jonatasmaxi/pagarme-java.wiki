### Tópicos:

* [Obtendo dados de um recebível cadastrado](#obtendo-dados-de-um-recebível-cadastrado)
* [Listando recebíveis cadastrados](#listando-recebíveis-cadastrados)


### Obtendo dados de um recebível cadastrado

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**payable_id**|_int_|ID do recebível.|`573310`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Payable;

PagarMe.init("SUA_API_KEY");

int payable_id = 573310;
Payable payable = new Payable().find(payable_id);

```



### Listando recebíveis cadastrados

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|page|_inte_|Paginação de resultados. Valor default: `null`.|`null`|
|count|_inte_|Quantidade de registros a retornar por página. Valor default: `null`.|`null`|

#### Exemplo

```
import java.util.Collection;

import org.joda.time.DateTime;

import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Payable;
import me.pagar.model.filter.PayableQueriableFields;

PagarMe.init("SUA_API_KEY");

Integer count = 10;
Integer page = 1;
Collection<Payable> payables = new Payable().findCollection(count, page);

```
