### Tópicos:

* [Criando um recebedor](#criando-um-recebedor)
* [Retornando todos os recebedores](#retornando-todos-os-recebedores)
* [Retornando um recebedor](#retornando-um-recebedor)
* [Atualizando um recebedor](#atualizando-um-recebedor)
* [Saldo geral de um recebedor específico](#saldo-geral-de-um-recebedor-específico)

#### Criando um recebedor

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**bank_account_id**|int|Id de uma conta bancária existente|`17490076`|
|transferInterval|_TransferInterval_|Frequência na qual o recebedor irá ser pago. Valor default: null|`daily`, `weekly`, `monthly`|
|transfer_day|_int_|Dia no qual o recebedor vai ser pago. Valor default: null|0 para `daily`, de 1 à 5 para `weekly`, de 1 e 31` para `monthly`|
|transfer_enabled|_boolean_|Variável que indica se o recebedor pode receber os pagamentos automaticamente. Valor default: `false`|`true`|
|automaticAnticipationEnabled|_boolean_|Identifica se o recebedor está habilitado para receber automaticamente ou não o valor disponível para antecipação. Valor default: `false`|`true`
|anticipatableVolumePercentage|_int_|Porcentagem do valor passível de antecipação que será antecipado automaticamente. Valor default: `0`|42|

#### Exemplo
```
import me.pagar.model.PagarMe;
import me.pagar.model.Recipient;
import me.pagar.model.Recipient.TransferInterval;

PagarMe.init("SUA_API_KEY");
Recipient recipient = new Recipient();
recipient.setAnticipatableVolumePercentage(85);
recipient.setAutomaticAnticipationEnabled(true);
recipient.setBankAccountId(17490076);
recipient.setTransferDay(5);
recipient.setTransferEnabled(true);
recipient.setTransferInterval(TransferInterval.WEEKLY);
recipient.save();

```

#### Retornando todos os recebedores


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
import me.pagar.model.Recipient;

PagarMe.init("SUA_API_KEY");
int count = 10;
int page = 1;
Collection<Recipient> recipients = new Recipient().findCollection(count, page);

```

#### Retornando um recebedor

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient_id**|_String_|Id de recebedor desejado|re_cj3g1cml000e75f6ehjnpsl9y|

#### Exemplo
```
import me.pagar.model.PagarMe;
import me.pagar.model.Recipient;

PagarMe.init("SUA_API_KEY");

String recipientId = "re_cj3g1cml000e75f6ehjnpsl9y";
Recipient recipient = new Recipient().find(recipientId);
```

#### Atualizando um recebedor

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient**|_me\pagar\model\Recipient_|Objeto `Recipient` coms os atributos atualizados|`new \PagarMe\Sdk\Recipient\Recipient`|

#### Exemplo
```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Recipient;

PagarMe.init("SUA_API_KEY");
Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");

recipient.setAnticipatableVolumePercentage(94);
recipient.setAutomaticAnticipationEnabled(true);
recipient.setTransferDay(3);
recipient.setTransferEnabled(true);
recipient.setTransferInterval(Recipient.TransferInterval.WEEKLY);
recipient.save();
```


#### Saldo geral de um recebedor específico

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**Recipient**|_\me\pagar\model\Recipient_|Objeto `Recipient`|`Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");`|

#### Exemplo
```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Recipient;

PagarMe.init("SUA_API_KEY");
Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");

recipient.setAnticipatableVolumePercentage(94);
recipient.setAutomaticAnticipationEnabled(true);
recipient.setTransferDay(3);
recipient.setTransferEnabled(true);
recipient.setTransferInterval(Recipient.TransferInterval.WEEKLY);
recipient.save();
```
