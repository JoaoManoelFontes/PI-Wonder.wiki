# Wonder App — Documentação Técnica (PI III)

Bem-vindo à documentação oficial da nova fase do **Wonder App** para o Projeto Integrador (DSC, Teste de Software e Gerência de Projetos).

Nesta etapa, o backend está sendo evoluído da arquitetura legada em Python/FastAPI para uma solução corporativa baseada em **Java 21 / Spring Boot 4.x** e estrutura **Maven Multi-Module**.

---

### 🗺️ Documentos Principais

#### 1. [[Plano-de-Migracao|Plano de Migração]]
Mapeamento completo da transição do backend Python para Java/Spring Boot:
* **Contratos TO-BE:** 60 endpoints da nova API e substituição de rotas legadas.
* **Cronograma em Fases:** Do setup básico (F1) até a limpeza final (F8).
* **Segurança & Integração:** Login Keycloak via PKCE no mobile e `/auth/me` com ID numérico local.

#### 2. [🧪 Plano de Testes (Google Drive)](https://1drv.ms/x/c/657ac4df7a6cb9fc/IQAXO6KlLZ-jTYoRPTilrd_hAT9IFE98F_VEdwRbhL4qVAY?e=HUYJg6)
Estratégia e métricas de qualidade para o novo backend corporativo:
* **Escopo:** Mapeamento do que está dentro e fora do escopo de testes nesta versão.
* **Pirâmide de Testes:** Proporção de testes unitários (JUnit + Mockito), integração (Testcontainers), E2E (Playwright) e carga (K6_.

---

### 🏛️ Registros de Decisão Arquitetural (ADRs)

* **[[ADR-001]]**: Manter a solução existente do Wonder App e migrar sua stack para Java/Spring Boot.
* **[[ADR-002]]**: Adotar arquitetura Maven Multi-Module (Core, Notification Service e Export Worker).

---

### 🔗 Referências da Arquitetura Legada

Para consultar diagramas C4 antigos, modelagem lógica de dados original, especificação de requisitos e históricos da versão legada:

* 📦 **[Repositório do Projeto antigo](https://github.com/llwkascarvalho/wonder-app)**