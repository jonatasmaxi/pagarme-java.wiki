### Tópicos

* [Saldo geral das operações de sua empresa](#saldo-geral-das-operações-de-sua-empresa)

### Saldo geral das operações de sua empresa

#### Exemplo

```
import me.pagar.model.Balance;
import me.pagar.model.PagarMe;
import me.pagar.model.PagarMeException;
import me.pagar.model.Recipient;

PagarMe.init("SUA_API_KEY");
    	
Balance b = new Recipient().find("ID_RECEBEDOR_PRINCIPAL").balance();

int available = b.getAvailable().getAmount();

int waitingFunds = b.getWaitingFunds().getAmount();

int transferred = b.getTransferred().getAmount();

```