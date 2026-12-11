# Rosa & Cia — E-commerce, gestão e analytics para uma floricultura

Projeto final do curso de Análise e Desenvolvimento de Sistemas da **São Paulo Tech School (SPTech)**, desenvolvido em equipe para um cliente real: uma floricultura de São Paulo com mais de 30 anos de mercado.

A plataforma junta a loja virtual, o atendimento no balcão e a gestão do negócio em um só sistema: catálogo, sacola, pedidos com entrega ou retirada agendada, pagamento via Pix, gestão de clientes e produtos, e painéis financeiros para a dona da loja acompanhar vendas e caixa.

> O código-fonte fica nos repositórios privados da organização do projeto. Este repositório é uma vitrine: descreve a solução, a arquitetura e a minha parte no desenvolvimento, sem reproduzir o código da equipe.

## Arquitetura

```mermaid
flowchart LR
    U[Clientes e funcionários] --> FE[Front-end<br/>React 19 + Vite]
    FE -->|REST + WebSocket/STOMP| BE[Back-end<br/>Spring Boot 3 · Java 21]
    BE --> DB[(PostgreSQL)]
    BE --> R[(Redis)]
    BE -->|POST /internal/payments| PAY[ms-pagamentos<br/>Spring Boot · outbox]
    PAY -->|Pix| AB[Abacate Pay]
    AB -->|webhook HMAC| PAY
    PAY -->|payment.status.updated| MQ[[RabbitMQ]]
    MQ --> BE
    AN[Analytics<br/>Python · FastAPI] --> DW[(PostgreSQL<br/>raw · clean · analytics)]
```

A infraestrutura (rede e instâncias na AWS) é criada com Terraform, e os serviços sobem em contêineres Docker.

| Componente | Responsabilidade | Stack |
| --- | --- | --- |
| Front-end | Loja pública e área administrativa | React 19, Vite, React Router, Axios, Firebase Auth, STOMP/SockJS, Recharts |
| Back-end | Catálogo, sacola, pedidos, vendas, relatórios, autenticação | Spring Boot 3, Java 21, JPA, PostgreSQL, Redis, RabbitMQ, WebSocket |
| Pagamentos | Cobranças Pix e atualização assíncrona do pedido | Microsserviço Spring Boot, padrão Outbox, webhooks com HMAC, RabbitMQ |
| Analytics | Ingestão, limpeza e indicadores para planejamento de compras | Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL |
| Infraestrutura | Rede e instâncias na AWS, implantação com contêineres | Terraform, AWS, Docker Compose |

## Minha contribuição

Trabalhei no **front-end administrativo**, nas telas que a equipe da loja usa no dia a dia:

- **Mercadinho (PDV de balcão):** tela de venda direta com busca de produtos, carrinho com ajuste de quantidade, escolha da forma de pagamento, opção de entrega ou retirada e histórico de vendas paginado, integrada à API de vendas.
- **Agendamento de entrega e retirada:** modal com preenchimento do endereço pelo CEP, cálculo de frete, validação do raio de entrega, dados de quem envia e quem recebe, cartão com mensagem e data agendada.
- **Dashboard administrativo:** painéis de balanço financeiro, fluxo de caixa, gestão de pedidos e meios de pagamento mais usados, cada um com filtro próprio de período e carregamento independente.
- **Gestão de clientes:** melhorias na listagem e no cadastro de clientes e endereços, e ajustes nas telas de produtos, promoções e funcionários.

Tecnologias que usei: React, JavaScript, CSS Modules, Axios, consumo de APIs REST e organização de componentes em Atomic Design (atoms, molecules, organisms, templates).

## Equipe

Projeto desenvolvido por uma equipe de 6 estudantes da SPTech, com back-end, pagamentos, analytics e infraestrutura feitos pelos demais integrantes. Os créditos de cada parte pertencem a quem a construiu.

## Contato

Mateus Roque Pereira · [LinkedIn](https://www.linkedin.com/in/mateussroque) · [GitHub](https://github.com/mateussroque)
