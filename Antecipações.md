### Tópicos:

* [Criando uma antecipação](#criando-uma-antecipação)
* [Obtendo os limites de antecipação](#obtendo-os-limites-de-antecipação)
* [Confirmando uma antecipação building](#confirmando-uma-antecipação-building)
* [Cancelando uma antecipação pending](#cancelando-uma-antecipação-pending)
* [Deletando uma antecipação building](#deletando-uma-antecipação-building)
* [Retornando todas as antecipações](#retornando-todas-as-antecipações)

#### Criando uma antecipação

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient**|_\me\pagar\model\Recipient_| Objeto `Recipient` contendo o Id do recebedor| `Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");`
|**paymentDate**|_\DateTime_|Objeto `\DateTime` com data que você deseja receber a antecipação em sua conta Pagar.me|`new DateTime()`
|**timeframe**|TimeFrame|Define o período de onde os recebíveis serão escolhidos. `start` define recebíveis próximos, perto de serem pagos, e `end` define recebíveis longes, no final de todos recebíveis que você possui para receber| `start`|
|**requested_amount**|int|Valor líquido, em centavos, que você deseja receber de antecipação|`140690`|
|**building**|boolean|Define se a antecipação deve retornar com status building, para building=true, para possíveis ajustes no valor da antecipação, ou se a transferência é criada diretamente, para building=false e a antecipação já vai diretamente para a aprovação do Pagar.me. OBS: Caso você deseje alterar a antecipação após confirmar, você tem 5 minutos antes que a antecipação building seja destruída automaticamente|true|

#### Exemplo

```
import org.joda.time.DateTime;

import me.pagar.model.BulkAnticipation;
import me.pagar.model.BulkAnticipation.Timeframe;
import me.pagar.model.PagarMe;
import me.pagar.model.Recipient;

PagarMe.init("SUA_API_KEY");

String recipientId = "re_ciu4jif1j007td56dsm17yew9";
Recipient recipient = new Recipient().find(recipientId);
DateTime paymentDate = new DateTime().plusDays(7);
int requestedAmount = 13000;
boolean build = true;
BulkAnticipation anticipation = new BulkAnticipation();
anticipation.setRequiredParametersForCreation(
  paymentDate, 
  Timeframe.END, 
  requestedAmount, 
  build
);
anticipation = recipient.anticipate(anticipation);
```

#### Obtendo os limites de antecipação

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient**|_\me\pagar\model\Recipient_|Objeto `Recipient` contendo Id do recebedor|`Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");`|
|**paymentDate**|_\DateTime_|Data de pagamento deseja para a antecipação, ou seja, data em que você deseja que o dinheiro esteja em sua conta Pagar.me disponível para saque|`new \DateTime`|
|**timeframe**|TimeFrame|Define o período de onde os recebíveis serão escolhidos. `start` define recebíveis próximos, perto de serem pagos, e `end` define recebíveis longes, no final de todos recebíveis que você possui para receber|`'end'`|

#### Exemplo

```
import org.joda.time.DateTime;

import me.pagar.model.BulkAnticipation;
import me.pagar.model.BulkAnticipation.Timeframe;
import me.pagar.model.PagarMe;
import me.pagar.model.Recipient;

PagarMe.init("SUA_API_KEY");

String recipientId = "re_ciu4jif1j007td56dsm17yew9";
Recipient recipient = new Recipient().find(recipientId);
DateTime paymentDate = new DateTime().plusDays(7);
recipient.getMaxAnticipationLimit(paymentDate, Timeframe.END);
recipient.getMinAnticipationLimit(paymentDate, Timeframe.END);
```

#### Confirmando uma antecipação building

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient**|_\PagarMe\Sdk\Recipient\Recipient_|Objeto `\PagarMe\Sdk\Recipient\Recipient` contendo Id do recebedor|`new \PagarMe\Sdk\Recipient\Recipient(['id' => 're_ci7nhf1ay0007n016wd5t22nl'])`|
|**bulkAnticipation**|_\me\pagar\modelBulkAnticipation\BulkAnticipation_|Objeto`BulkAnticipation` contendo Id da antecipação a ser confirmada| `BulkAnticipation anticipiation = (BulkAnticipation) recipient.findAnticipations(10, 1).toArray()[0];`|

#### Exemplo

```
import me.pagar.model.BulkAnticipation;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Recipient;
import org.joda.time.DateTime;

PagarMe.init("SUA_API_KEY");

Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");

BulkAnticipation anticipiation = (BulkAnticipation) recipient.findAnticipations(10, 1).toArray()[0];
BulkAnticipation confirmedAnticipation = recipient.confirmBulkAnticipation(anticipation);
```

#### Cancelando uma antecipação pending

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient**|_\PagarMe\Sdk\Recipient\Recipient_|Objeto `\PagarMe\Sdk\Recipient\Recipient` contendo Id do recebedor|`new \PagarMe\Sdk\Recipient\Recipient(['id' => 're_ci7nhf1ay0007n016wd5t22nl'])`|
|**bulkAnticipation**|_\me\pagar\modelBulkAnticipation\BulkAnticipation_|Objeto`BulkAnticipation` contendo Id da antecipação a ser confirmada| `BulkAnticipation anticipiation = (BulkAnticipation) recipient.findAnticipations(10, 1).toArray()[0];`|

#### Exemplo

```
import me.pagar.model.BulkAnticipation;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Recipient;
import org.joda.time.DateTime;

PagarMe.init("SUA_API_KEY");
Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");

BulkAnticipation anticipiation = (BulkAnticipation) recipient.findAnticipations(10, 1).toArray()[0];

BulkAnticipation cancelledAnticipation = recipient.cancelAnticipation(anticipiation);

```

#### Deletando uma antecipação building

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient**|_\PagarMe\Sdk\Recipient\Recipient_|Objeto `\PagarMe\Sdk\Recipient\Recipient` contendo Id do recebedor|`new \PagarMe\Sdk\Recipient\Recipient(['id' => 're_ci7nhf1ay0007n016wd5t22nl'])`|
|**bulkAnticipation**|_\me\pagar\modelBulkAnticipation\BulkAnticipation_|Objeto`BulkAnticipation` contendo Id da antecipação a ser confirmada| `BulkAnticipation anticipiation = (BulkAnticipation) recipient.findAnticipations(10, 1).toArray()[0];`|
#### Exemplo

```
import me.pagar.model.BulkAnticipation;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Recipient;
import org.joda.time.DateTime;

PagarMe.init("SUA_API_KEY");
Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");

BulkAnticipation anticipation = new BulkAnticipation();
anticipation.setRequiredParametersForCreation(
  new DateTime().plusDays(7),
  BulkAnticipation.Timeframe.END,
  1000,
  true
);

BulkAnticipation createdAnticipation = recipient.anticipate(anticipation);

recipient.deleteAnticipation(createdAnticipation);
```

#### Retornando todas as antecipações

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient**|_\PagarMe\Sdk\Recipient\Recipient_|Objeto `\PagarMe\Sdk\Recipient\Recipient` contendo Id do recebedor|`new \PagarMe\Sdk\Recipient\Recipient(['id' => 're_ciu4jif1j007td56dsm17yew9'])`|
|page|_integer_|Paginação de resultados. Valor default: `null`.|`null`|
|count|_integer_|Quantidade de registros a retornar por página. Valor default: `null`.|`null`|

#### Exemplo

```
import java.util.Collection;

import me.pagar.model.BulkAnticipation;
import me.pagar.model.PagarMe;
import me.pagar.model.Recipient;

PagarMe.init("SUA_API_KEY");
Recipient recipient = new Recipient().find("re_ciu4jif1j007td56dsm17yew9");
int count = 10;
int page = 1;
Collection<BulkAnticipation> bulkAnticipations = recipient.findAnticipations(count, page);
```
