# INSTITUTO FEDERAL DO CEARÁ – IFCE CAMPUS BOA VIAGEM  

**Aluno:** Gabriel Uaren  
**Professor:** Renato William  
**Disciplina:** Arquitetura de Sistemas  

---

## Questão 1
A classe faz coisa demais. Ela cuida dos dados do pedido, calcula desconto, salva no banco, manda e-mail e ainda imprime relatório. São 5 responsabilidades diferentes numa classe só.

## Questão 2
São 5 razões para mudar: mudar como o pedido funciona, mudar a lógica de desconto, trocar o banco de dados, trocar o serviço de e-mail e mudar como o relatório é gerado ou impresso.

## Questão 3
Pedido, DescontoService, PedidoRepository, NotificacaoService, RelatorioPedido, ImpressorPedido.

## Questão 4
Em vez de if/else, cria uma interface e uma classe por tipo de desconto:

```ts
interface EstrategiaDesconto {
  calcular(total: number): number;
}

class DescontoVIP implements EstrategiaDesconto {
  calcular(total) { return total * 0.8; }
}

class DescontoCupom10 implements EstrategiaDesconto {
  calcular(total) { return total * 0.9; }
}
````

Pra adicionar novo desconto, só cria uma classe nova. Não mexe em nada que já existe.

## Questão 5

No código original teria que entrar no método e adicionar mais um if. Com OCP, só cria uma classe nova:

```ts
class DescontoAniversario implements EstrategiaDesconto {
  calcular(total) { return total * 0.85; }
}
```

Zero linhas alteradas no que já existia.

## Questão 6

Composição. O serviço recebe a estratégia de fora, então dá pra trocar ou combinar descontos sem mexer na hierarquia de classes.

## Questão 7

Não deveria existir esse método ali. Mas se tiver que escolher, retornar 0 é menos pior do que lançar erro.

## Questão 8

Sim, viola. Se o código espera um número e recebe uma exceção, o programa quebra. A subclasse não tá cumprindo o contrato da classe pai.

## Questão 9

```ts
abstract class Pedido {
  calcularTotal(): number { ... }
}

interface PedidoComEntrega {
  calcularFrete(): number;
}

class PedidoFisico extends Pedido implements PedidoComEntrega {
  calcularFrete() { return 15; }
}

class PedidoDigital extends Pedido {
  // sem frete
}
```

## Questão 10

Não. Quem só exporta PDF não deveria precisar implementar nada relacionado à impressora.

## Questão 11

```ts
interface Imprimivel {
  imprimir(conteudo: string): void;
}

interface Exportavel {
  exportar(conteudo: string): string;
}
```

Cada serviço implementa só o que usa.

## Questão 12

```ts
class PedidoService {
  constructor(
    private repo: PedidoRepositorio,
    private notif: NotificacaoService
  ) {}

  processar(pedido: Pedido) {
    this.repo.salvar(pedido);
    this.notif.notificar(
      pedido.cliente.email,
      `Pedido ${pedido.id} confirmado!`
    );
  }
}
```

A classe não instancia nada, recebe tudo pronto.

## Questão 13

```ts
class MockRepositorio implements PedidoRepositorio {
  pedidoSalvo = null;

  salvar(pedido) {
    this.pedidoSalvo = pedido;
  }
}

it('deve salvar o pedido', () => {
  const repo = new MockRepositorio();
  const service = new PedidoService(repo, new MockNotificacao());

  service.processar(new Pedido(1, cliente, itens));

  expect(repo.pedidoSalvo?.id).toBe(1);
});
```

Testa tudo sem precisar de banco, e-mail ou internet.

## Questão 14

Só cria uma classe nova e passa ela no lugar:

```ts
class SMSNotificacaoService implements NotificacaoService {
  notificar(email, msg) {
    /* API de SMS */
  }
}
```

O resto do sistema não muda nada.

```

