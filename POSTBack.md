### Tópicos:

* [Retornando todos os POSTbacks](#retornando-todos-os-postbacks)
* [Retornando um POSTback](#retornando-um-postback)
* [Reenviando um POSTback](#reenviando-um-postback)
* [Validando um POSTback](#validando-um-postback)


### Retornando todos os POSTbacks

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**Transaction**|_me\pagar\model\Transaction_|Objeto `Transaction` contendo o id da transação relacionado às análises| `new Transaction().find('id');`|

#### Exemplo

```
```

### Retornando um POSTback

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**Transaction**|_me\pagar\model\Transaction_|Objeto `Transaction` contendo o id da transação relacionado às análises| `new Transaction().find('id');`|
|**postbackId**|_String_|Id do postback a ser consultado| `po_ciat6ssga0022k06ng8vxg`
#### Exemplo

```

```

### Reenviando um POSTback

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**Transaction**|_me\pagar\model\Transaction_|Objeto `Transaction` contendo o id da transação relacionado às análises| `new Transaction().find('id')`|
|**postbackId**|_String_|Id do postback a ser reenviado| `po_ciat6ssga0022k06ng8vxg`
#### Exemplo

```
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Transaction;
import me.pagar.model.Postback;

PagarMe.init("SUA_API_KEY");

Transaction tx = new Transaction().find(1662527);
tx.postbackRedeliver("po_cj4haa8l4131bpi73glgzbnpp");
```


### Validando um POSTback

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**payload**|_String_|Conteúdo do payload recebido| `data=false&random=postback&any=content`|
|**signature**|_String_|Assinatura do postback, contido no header `X-Hub-Signature`| `sha1=0c533b2efaccae059e741a50babd3e3dd51d466b`
#### Exemplo
                
```
```