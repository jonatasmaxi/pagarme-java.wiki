### Tópicos:

* [Cadastrar uma nova conta bancária](#cadastrar-uma-nova-conta-bancária)
* [Obter dados de uma conta bancária cadastrada](#obter-dados-de-uma-conta-bancária-cadastrada)
* [Obter lista de contas bancárias cadastradas](#obter-lista-de-contas-bancárias-cadastradas)

### Cadastrar uma nova conta bancária

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**bank_code**|_String_|Código do banco. Deve conter 3 caracteres, apenas números.|`341`|
|**agencia**|_String_|Agência onde a conta foi criada. Limite de 5 caracteres, apenas números.|`0932`|
|**conta**|_String_|Número da conta bancária.|`58054`|
|**conta_dv**|_String_|Dígito validador da conta bancária.|`5`|
|**document_number**|_String_|Documento identificador do titular da conta (CPF ou CNPJ).|`26268738888`|
|**legal_name**|_String_|Nome completo (se pessoa física) ou razão social (se pessoa jurídica).|`API BANK ACCOUNT`|
|**agencia_dv**|_String_|Dígito validador da agência bancária. Valor default: `null`.|`1`|
|**type**|_BankAccountType_|Tipo de conta bancária, valor default: `conta_corrente`.|`conta_corrente`, `conta_poupanca`, `conta_corrente_conjunta`, `conta_poupanca_conjunta`|

#### Exemplo

```
import me.pagar.model.BankAccount;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;

PagarMe.init("SUA_API_KEY");

BankAccount account = new BankAccount();
account.setAgencia("0192");
account.setAgenciaDv("0");
account.setConta("03245");
account.setContaDv("0");
account.setBankCode("341");
account.setDocumentNumber("26268738888");
account.setLegalName("API BANK ACCOUNT");
account.save();

```


### Obter dados de uma conta bancária cadastrada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**bankAccountId**|_int_|ID de um Cartão já criado.|`4840`|

#### Exemplo

```
import me.pagar.model.BankAccount;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;

PagarMe.init("SUA_API_KEY");

BankAccount accounts = new BankAccount().find(17365090);


```

### Obter lista de contas bancárias cadastradas

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|page|_integer_|Paginação de resultados. Valor default: `null`.|`null`|
|count|_integer_|Quantidade de registros a retornar por página. Valor default: `null`.|`null`|

#### Exemplo

```
import me.pagar.model.BankAccount;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;

PagarMe.init("SUA_API_KEY");

Integer count = 10;
Integer page = 1;
Collection<BankAccount> accounts = new BankAccount().findCollection(count, page);
```
