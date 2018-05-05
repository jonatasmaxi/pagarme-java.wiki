### Tópicos:

* [Criando um novo plano](#criando-um-novo-plano)
* [Obtendo um plano já criado](#obtendo-um-plano-já-criado)
* [Obter uma lista de planos](#obter-uma-lista-de-planos)
* [Atualizando um plano](#atualizando-um-plano)

### Criando um novo plano

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**amount**|_int_|Valor que será cobrado recorrentemente, sem divisor de centavos.|R$ 49,90 == `4990`|
|**days**|_int_|Prazo, em dias, para cobrança das parcelas.|`30`|
|**name**|_String_|Nome do plano.|`Plano Especial`|
|trialDays|_int_|Dias para teste gratuito do produto. Valor começará a ser cobrado no dia `trialDays` + 1. Valor default: `0`.|`0`|
|paymentsMethods|_array_|Meios de pagamentos aceitos. Pode ser boleto, cartão de crédito ou ambos. Valor default: `[]`.|`['boleto', 'credit_card']`,`['boleto']` ou `['credit_card']`.|
|charges|_int_|Número de cobranças que poderão ser feitas nesse plano. Veja [mais detalhes na documentação.](https://docs.pagar.me/api/#criando-planos)|`null`|
|installments|_int_|Número de parcelas entre cada charge. Veja [mais detalhes na documentação.](https://docs.pagar.me/api/#criando-planos).|`1`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Plan;

PagarMe.init("SUA_API_KEY");

Plan plan = new Plan();
Integer amount = 15000;
Integer days = 30;
String name = "The Pro Plan - Platinum  - Best Ever";
plan.setCreationParameters(amount, days, name);
plan.save();

```


### Obtendo um plano já criado

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**plan_id**|_int_|ID do plano criado.|`13580`|

#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Plan;

PagarMe.init("SUA_API_KEY");
int plan_id = 13580;
Plan plan = new Plan().find(plan_id);

```


### Obter uma lista de planos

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
import me.pagar.model.Plan;

PagarMe.init("SUA_API_KEY");
int count = 10;
int page = 1;

Collection<Plan> plans = new Plan().findCollection(count, page);

```


### Atualizando um plano

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**plan**|_\me\pagar\model\Plan_|Objeto da classe `Plan`.|`new Plan()`|

#### Exemplo



````
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Plan;

PagarMe.init("SUA_API_KEY");
Plan planF = new Plan();
planF.setName("The Pro Plan - John");
planF.setTrialDays(7500);
planF.setId("ID DO PLANO A SER ATUALIZADO");
planF.save();

````

