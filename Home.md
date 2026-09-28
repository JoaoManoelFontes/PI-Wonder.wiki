# Wonder App — Documentação Técnica (PI III)

Bem-vindo à documentação oficial da nova fase do **Wonder App** para o Projeto Integrador (DSC, Teste de Software e Gerência de Projetos).

Nesta etapa, o backend está sendo evoluído da arquitetura legada em Python/FastAPI para uma solução corporativa baseada em **Java 21 / Spring Boot 4.x** e estrutura **Maven Multi-Module**.

## Sobre o Wonder

O Wonder é uma plataforma de agendamento de serviços de beleza que conecta clientes e prestadores. Seu objetivo é facilitar a busca por profissionais, a consulta de serviços e horários disponíveis e a realização de agendamentos em um único ambiente.

Para os prestadores, a plataforma oferece recursos para organizar o perfil profissional, cadastrar serviços, informar horários disponíveis e acompanhar os atendimentos. A administração do sistema será responsável pela aprovação de prestadores, pelo gerenciamento de categorias e pelo acompanhamento da operação.

### Perfis de usuário

* **Cliente:** consulta prestadores, serviços e horários, realiza agendamentos e acompanha seus atendimentos.
* **Prestador:** mantém seu perfil, seus serviços e sua disponibilidade e acompanha os agendamentos recebidos.
* **Administrador:** aprova prestadores, gerencia categorias e acompanha informações administrativas do sistema.

### Funcionalidades previstas para o MVP

* Autenticação e gerenciamento de usuários.
* Cadastro e consulta de prestadores.
* Catálogo de categorias e serviços.
* Gerenciamento de disponibilidade.
* Criação, consulta e cancelamento de agendamentos.
* Notificações relacionadas aos agendamentos.
* Operações administrativas.
* Geração assíncrona de relatórios e exportações.

### Situação atual do projeto

O Wonder está passando por uma nova etapa de desenvolvimento. A solução anterior permanece como referência para o domínio, os requisitos e os fluxos já estudados, mas o backend está sendo reconstruído em Java com Spring Boot.

A arquitetura atual concentra as principais regras de negócio na aplicação Core e separa o processamento assíncrono de notificações e relatórios. Como o sistema ainda está em construção, as funcionalidades e decisões documentadas poderão ser refinadas ao longo do desenvolvimento.

---

### 🗺️ Documentos Principais

#### 1. [[Plano-de-Migracao|Plano de Migração]]
Mapeamento completo da transição do backend Python para Java/Spring Boot:
* **Contratos TO-BE:** 60 endpoints da nova API e substituição de rotas legadas.
* **Cronograma em Fases:** Do setup básico (F1) até a limpeza final (F8).
* **Segurança e Integração:** Login Keycloak via PKCE no mobile e `/auth/me` com ID numérico local.

#### 2. [🧪 Plano de Testes](https://docs.google.com/document/d/1PZJ5rx4n355ReH5fsPDThg5Z-h56q5IGfmhdRNFrKTc/edit?usp=sharing)
Estratégia e planejamento da qualidade para o novo backend corporativo:
* **Escopo:** Mapeamento do que está dentro e fora do escopo de testes nesta versão.
* **Pirâmide de Testes:** Base majoritária de testes unitários, camada intermediária de integração e mensageria e topo reduzido de testes de sistema e ponta a ponta. Testes de carga serão tratados como uma atividade complementar.

---

### 🏛️ Registros de Decisão Arquitetural (ADRs)

* **[[ADR-001|ADR‐001]]**: Manter a solução existente do Wonder App e migrar sua stack para Java/Spring Boot.
* **[[ADR-002|ADR‐002]]**: Adotar arquitetura Maven Multi-Module (Core, Notification Service e Export Worker).
* **[[ADR-003|ADR‐003]]**: Escolher descentralizar o fluxo de cadastro e autenticação utilizando Keycloak.

---

### 🔗 Referências da Arquitetura Legada

Para consultar diagramas C4 antigos, modelagem lógica de dados original, especificação de requisitos e históricos da versão legada:

* 📦 **[Repositório do Projeto antigo](https://github.com/llwkascarvalho/wonder-app)**