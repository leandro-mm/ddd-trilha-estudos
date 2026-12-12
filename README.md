# Trilha de Estudos em Domain-Driven Design (8 Semanas)

![Status](https://img.shields.io/badge/status-em%20andamento-blue)
![Duracao](https://img.shields.io/badge/dura%C3%A7%C3%A3o-8%20semanas-green)
![Ritmo](https://img.shields.io/badge/ritmo-5%20a%207h%2Fsemana-orange)

Roteiro prático para aprender **Domain-Driven Design (DDD)** evoluindo **um único projeto** rico em regras de negócio do início ao fim. A trilha avança em três etapas:

1. **Semanas 1–2:** Descoberta e fronteiras estratégicas
2. **Semanas 3–5:** Modelagem tática e invariantes de negócio
3. **Semanas 6–8:** Eventos, isolamento arquitetural e testes

> **Dica inicial:** Escolha um domínio com regras claras desde o primeiro dia (ex.: reservas de espaços/equipamentos, assinaturas e faturamento, ou gestão de pedidos e estoque) e mantenha o mesmo projeto durante as 8 semanas.

---

## Visão Geral do Cronograma

| Semana | Etapa | Foco | Prática Principal | Entrega | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **01** | Estratégia | Linguagem e Subdomínios | Glossário e Core/Supporting | Mapa de subdomínios | [ ] |
| **02** | Estratégia | Bounded Contexts | Event Storming e Context Map | Diagrama de contextos | [ ] |
| **03** | Tática | Value Objects e Entidades | Modelos imutáveis e identidade | VOs e Entidades testados | [ ] |
| **04** | Tática | Agregados e Invariantes | Limites de consistência | Agregados com regras de guarda | [ ] |
| **05** | Tática | Domain Services e Repositórios | Regras multi-entidade e persistência | Ports de repositório | [ ] |
| **06** | Eventos e Arquitetura | Domain Events e Consistência | Eventos de domínio e políticas | Fluxo orientado a eventos | [ ] |
| **07** | Eventos e Arquitetura | Hexagonal / Clean Arch | Isolar núcleo de ORM e HTTP | Núcleo sem dependências externas | [ ] |
| **08** | Fechamento | Testes e Refatoração | Testes de unidade e revisão final | Projeto completo e retrospectiva | [ ] |

---

## Semanas 1–2: Fundamentos Estratégicos e Descoberta

**Tópicos:** Linguagem Ubíqua; subdomínios (*Core*, *Supporting* e *Generic*); *Bounded Contexts*; *Context Mapping* (*Customer-Supplier*, *Conformist*, *Anti-Corruption Layer*); *Event Storming* para mapear comandos, eventos, políticas e *read models*.

### Exercícios
- [ ] Escrever um glossário com 10 a 15 termos do domínio escolhido, destacando onde o mesmo termo muda de sentido.
- [ ] Conduzir um *Event Storming* (no papel, Miro, FigJam ou Excalidraw) levantando o fluxo principal e as exceções de negócio.
- [ ] Desenhar um *Context Map* indicando qual contexto é *Core* e como ele se integra a sistemas vizinhos ou legados.

### Critérios de conclusão
- [ ] Explicar o fluxo de negócio sem usar jargão técnico de banco de dados ou REST.
- [ ] Separar o *Core Domain* dos subdomínios *Supporting* e *Generic*.
- [ ] Definir pelo menos dois *Bounded Contexts* com fronteiras claras.

---

## Semanas 3–5: Modelagem Tática e Invariantes de Negócio

**Tópicos:** *Value Objects* imutáveis e autovalidados; *Entidades* com identidade e ciclo de vida; *Agregados* e *Aggregate Root*; invariantes transacionais; *Domain Services* vs. *Application Services*; interfaces de *Repository* orientadas ao agregado.

### Exercícios
- [ ] Implementar *Value Objects* (ex.: `Dinheiro`, `IntervaloDeDatas`, `SKU` ou `Documento`) que impeçam estados inválidos na construção e sejam comparáveis por valor.
- [ ] Modelar um *Aggregate Root* que proteja todas as invariantes internas (ex.: impedir reserva sobreposta ou confirmação de pedido vazio), alterando estado apenas via métodos expressivos do domínio.
- [ ] Criar a interface do repositório no domínio recebendo e devolvendo apenas o *Aggregate Root* (nunca entidades filhas soltas).

### Critérios de conclusão
- [ ] Nenhuma regra de negócio crítica depende de *getters/setters* públicos ou serviços externos para validar estado.
- [ ] Os agregados permanecem pequenos e com fronteira transacional clara.

---

## Semanas 6–8: Eventos, Arquitetura e Validação Prática

**Tópicos:** *Domain Events* para desacoplar consequências entre agregados ou contextos; consistência eventual vs. transação local; separação entre domínio, aplicação e infraestrutura (*Hexagonal / Ports & Adapters* ou *Clean Architecture*); testes unitários rápidos do núcleo.

### Exercícios
- [ ] Emitir um evento de domínio ao concluir uma operação relevante (ex.: `ReservaConfirmada` ou `FaturaEmitida`) e tratar uma ação secundária via política/handler.
- [ ] Isolar o pacote/projeto de domínio de frameworks web, bibliotecas HTTP e anotações de ORM, conectando persistência e mensageria apenas por *adapters*.
- [ ] Escrever uma suíte de testes unitários cobrindo todas as regras e falhas esperadas do domínio sem subir banco de dados ou servidor HTTP.

### Critérios de conclusão
- [ ] O núcleo de domínio roda e é testado em milissegundos sem infraestrutura externa.
- [ ] Registrar em uma retrospectiva o que mudaria na modelagem após testar o fluxo ponta a ponta.

---

## Sugestão de Organização do Repositório

```text
.
├── docs/
│   ├── glossario.md
│   ├── event-storming.png
│   └── context-map.png
├── src/
│   ├── domain/          # Entidades, Value Objects, Aggregates, Domain Events e Ports
│   ├── application/     # Casos de uso / Application Services e handlers
│   └── infrastructure/  # Adapters de persistência, HTTP e mensageria
├── tests/
│   └── domain/          # Testes unitários rápidos sem dependências externas
└── README.md
```

## Referências Recomendadas

- **Base conceitual:** *Domain-Driven Design: Tackling Complexity in the Heart of Software* — Eric Evans
- **Implementação prática:** *Implementing Domain-Driven Design* — Vaughn Vernon
- **Visão direta e pragmática:** *Domain-Driven Design Distilled* — Vaughn Vernon
- **Abordagem moderna:** *Learning Domain-Driven Design* — Vlad Khononov