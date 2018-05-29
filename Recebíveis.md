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
PagarMeService.DefaultApiKey = "SUA_API_KEY";
PagarMeService.DefaultEncryptionKey = "SUA_ENCRYPTION_KEY";

var payable = PagarMeService.GetDefaultService().Payables.Find("573310");

Console.Write(payable.Id);

```



### Listando recebíveis cadastrados

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";
PagarMeService.DefaultEncryptionKey = "SUA_ENCRYPTION_KEY";

var transaction = PagarMeService.GetDefaultService().Payables.FindAll(new Payable());

```
