# Design Pattern State

## 1. Introdução

O **State** é um padrão de projeto comportamental que permite que um objeto altere seu comportamento quando seu estado interno muda. Na prática, o objeto parece mudar de classe durante sua execução, pois cada estado possui sua própria implementação das ações disponíveis.

Esse padrão é útil quando um objeto apresenta comportamentos diferentes dependendo de sua situação atual. Em vez de concentrar todas as regras em grandes estruturas condicionais, como `if`, `else` ou `switch`, cada estado é representado por uma classe separada.

## 2. Problema

Considere um sistema de pedidos no qual um pedido pode estar nos seguintes estados:

- **Novo**: o pedido foi criado e ainda não foi pago;
- **Pago**: o pagamento foi confirmado;
- **Enviado**: o pedido foi despachado;
- **Cancelado**: o pedido foi cancelado.

As operações permitidas dependem do estado atual. Um pedido novo pode ser pago ou cancelado, enquanto um pedido enviado não pode mais ser cancelado. Sem o padrão State, essas regras poderiam ficar espalhadas em vários métodos:

```java
if (estado.equals("NOVO")) {
    // comportamento
} else if (estado.equals("PAGO")) {
    // outro comportamento
}
```

Conforme novos estados e regras são adicionados, esse código se torna mais difícil de compreender, testar e modificar.

## 3. Solução proposta

O padrão State transfere o comportamento específico de cada estado para objetos separados. O objeto principal, chamado de **Contexto**, mantém uma referência para o estado atual e delega a ele as operações.

Os principais participantes são:

| Participante | Responsabilidade |
| --- | --- |
| `Contexto` | Armazena o estado atual e disponibiliza as operações ao cliente. |
| `Estado` | Define a interface comum para todos os estados. |
| `Estados concretos` | Implementam os comportamentos e as transições de cada estado. |
| `Cliente` | Utiliza o contexto sem precisar conhecer os detalhes de cada estado. |

## 4. Estrutura

```mermaid
classDiagram
    class Pedido {
        -EstadoPedido estado
        +alterarEstado(EstadoPedido estado)
        +pagar()
        +enviar()
        +cancelar()
    }

    class EstadoPedido {
        <<interface>>
        +pagar(Pedido pedido)
        +enviar(Pedido pedido)
        +cancelar(Pedido pedido)
    }

    class EstadoNovo
    class EstadoPago
    class EstadoEnviado
    class EstadoCancelado

    Pedido --> EstadoPedido : estado atual
    EstadoPedido <|.. EstadoNovo
    EstadoPedido <|.. EstadoPago
    EstadoPedido <|.. EstadoEnviado
    EstadoPedido <|.. EstadoCancelado
```

## 5. Exemplo de implementação em Java

### 5.1 Interface dos estados

A interface define todas as operações que podem variar de acordo com o estado do pedido.

```java
public interface EstadoPedido {
    void pagar(Pedido pedido);
    void enviar(Pedido pedido);
    void cancelar(Pedido pedido);
}
```

### 5.2 Contexto

A classe `Pedido` representa o contexto. Ela recebe as solicitações do cliente e delega cada operação ao estado atual.

```java
public class Pedido {
    private EstadoPedido estado;

    public Pedido() {
        this.estado = new EstadoNovo();
    }

    public void alterarEstado(EstadoPedido novoEstado) {
        this.estado = novoEstado;
    }

    public void pagar() {
        estado.pagar(this);
    }

    public void enviar() {
        estado.enviar(this);
    }

    public void cancelar() {
        estado.cancelar(this);
    }
}
```

### 5.3 Estados concretos

#### Estado novo

```java
public class EstadoNovo implements EstadoPedido {
    @Override
    public void pagar(Pedido pedido) {
        System.out.println("Pagamento confirmado.");
        pedido.alterarEstado(new EstadoPago());
    }

    @Override
    public void enviar(Pedido pedido) {
        System.out.println("O pedido precisa ser pago antes do envio.");
    }

    @Override
    public void cancelar(Pedido pedido) {
        System.out.println("Pedido cancelado.");
        pedido.alterarEstado(new EstadoCancelado());
    }
}
```

#### Estado pago

```java
public class EstadoPago implements EstadoPedido {
    @Override
    public void pagar(Pedido pedido) {
        System.out.println("O pedido já foi pago.");
    }

    @Override
    public void enviar(Pedido pedido) {
        System.out.println("Pedido enviado.");
        pedido.alterarEstado(new EstadoEnviado());
    }

    @Override
    public void cancelar(Pedido pedido) {
        System.out.println("Pagamento estornado e pedido cancelado.");
        pedido.alterarEstado(new EstadoCancelado());
    }
}
```

#### Estado enviado

```java
public class EstadoEnviado implements EstadoPedido {
    @Override
    public void pagar(Pedido pedido) {
        System.out.println("O pedido já foi pago.");
    }

    @Override
    public void enviar(Pedido pedido) {
        System.out.println("O pedido já foi enviado.");
    }

    @Override
    public void cancelar(Pedido pedido) {
        System.out.println("Não é possível cancelar um pedido enviado.");
    }
}
```

#### Estado cancelado

```java
public class EstadoCancelado implements EstadoPedido {
    @Override
    public void pagar(Pedido pedido) {
        System.out.println("Não é possível pagar um pedido cancelado.");
    }

    @Override
    public void enviar(Pedido pedido) {
        System.out.println("Não é possível enviar um pedido cancelado.");
    }

    @Override
    public void cancelar(Pedido pedido) {
        System.out.println("O pedido já está cancelado.");
    }
}
```

### 5.4 Execução

```java
public class Main {
    public static void main(String[] args) {
        Pedido pedido = new Pedido();

        pedido.enviar();
        pedido.pagar();
        pedido.pagar();
        pedido.enviar();
        pedido.cancelar();
    }
}
```

Saída esperada:

```text
O pedido precisa ser pago antes do envio.
Pagamento confirmado.
O pedido já foi pago.
Pedido enviado.
Não é possível cancelar um pedido enviado.
```

## 6. Funcionamento das transições

O pedido começa no estado `EstadoNovo`. Quando o método `pagar()` é executado, o estado atual confirma o pagamento e altera o contexto para `EstadoPago`. Em seguida, a operação `enviar()` passa a executar o comportamento definido em `EstadoPago`, realizando a transição para `EstadoEnviado`.

As transições possíveis no exemplo são:

```mermaid
stateDiagram-v2
    [*] --> Novo
    Novo --> Pago : pagar
    Novo --> Cancelado : cancelar
    Pago --> Enviado : enviar
    Pago --> Cancelado : cancelar
    Enviado --> [*]
    Cancelado --> [*]
```

## 7. Vantagens

- Elimina grandes estruturas condicionais relacionadas ao estado;
- Separa o comportamento de cada estado em uma classe específica;
- Facilita a inclusão de novos estados;
- Torna as transições explícitas;
- Favorece o princípio da responsabilidade única;
- Facilita a criação de testes unitários para cada estado.

## 8. Desvantagens

- Aumenta a quantidade de classes do projeto;
- Pode ser desnecessário quando existem poucos estados e regras simples;
- As transições podem ficar distribuídas entre várias classes;
- Estados concretos podem ficar acoplados entre si ao criarem diretamente o próximo estado.

## 9. Quando utilizar

O padrão State é recomendado quando:

- O comportamento de um objeto depende fortemente do seu estado atual;
- Existem muitos condicionais verificando o estado do objeto;
- As regras de transição são complexas ou mudam com frequência;
- É importante isolar e testar o comportamento de cada estado.

Ele não costuma ser necessário quando o objeto possui poucos estados, comportamentos simples e baixa probabilidade de mudança.

## 10. State e Strategy

Os padrões **State** e **Strategy** possuem estruturas semelhantes, pois ambos utilizam composição e delegam comportamentos para outros objetos. A diferença principal está em sua intenção:

| State | Strategy |
| --- | --- |
| Representa diferentes estados de um objeto. | Representa diferentes formas de executar uma tarefa. |
| O estado pode mudar durante a execução. | A estratégia normalmente é escolhida pelo cliente. |
| As transições fazem parte do ciclo de vida do contexto. | As estratégias geralmente não controlam umas às outras. |

## 11. Conclusão

O padrão State organiza objetos cujo comportamento muda durante a execução. Ao substituir condicionais por classes de estado, o código se torna mais modular, legível e fácil de manter.

No exemplo apresentado, cada etapa do pedido possui regras próprias e controla suas transições. Dessa forma, a classe `Pedido` permanece simples e não precisa conhecer os detalhes de todos os comportamentos possíveis.

## 12. Referências

- GAMMA, Erich et al. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
- FREEMAN, Eric et al. *Head First Design Patterns*. O'Reilly Media, 2004.
- REFACTORING.GURU. *State*. Disponível em: <https://refactoring.guru/design-patterns/state>.
