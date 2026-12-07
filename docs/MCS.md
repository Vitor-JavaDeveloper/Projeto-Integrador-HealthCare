# Documentação de Manutenção e Configuração de Software (MCS) — HealthCare

**Projeto:** HealthCare — Sistema de Controle de Triagem Hospitalar  
**Repositório:** `https://github.com/Vitor-JavaDeveloper/Projeto-Integrador-HealthCare.git`  
**Versão da Baseline:** 2.1 (`06/12/2026`)  

---

## 1. Registro e Classificação de Solicitações de Mudança (Change Requests)

Durante o ciclo de desenvolvimento do HealthCare (entre a versão inicial v1.0 do TAP e a versão final entregue v2.1), foram registradas, classificadas e tratadas **6 Solicitações de Mudança (CRs)** reais para alinhar o sistema às necessidades operacionais da clínica e aos requisitos de infraestrutura.

| ID | Título da Mudança | Solicitante | Data | Tipo / Classificação | Prioridade | Status |
|---|---|---|---|---|---|---|
| **CR-01** | Migração do SGBD de MySQL para **PostgreSQL 16** | Equipe Back-end (Vitor / Ian) | 18/10/2026 | **Adaptativa** (Infraestrutura/Dados) | Alta | **Implementada e Aprovada** |
| **CR-02** | Substituição do Front-end de React para **HTML5, CSS3 e JavaScript puro** servido pelo Spring Boot | Equipe Front-end / UX (Daniel / Gabriel) | 25/10/2026 | **Adaptativa** (Arquitetura/Tecnologia) | Alta | **Implementada e Aprovada** |
| **CR-03** | Inclusão do módulo de **Gestão de Usuários** (HU09/RF09) e vínculo de login opcional para médicos (RD10) | Gerente / PO (Jordana / Patrocinador) | 05/11/2026 | **Evolutiva** (Novo Requisito Funcional) | Média | **Implementada e Aprovada** |
| **CR-04** | Inclusão da tela dedicada de **Atendimento Médico** (HU10/RF10) e referência de `FichaTriagem` em `HistoricoMedico` | Equipe Back-end (Ian / Vitor) | 12/11/2026 | **Evolutiva** (Fluxo Clínico) | Alta | **Implementada e Aprovada** |
| **CR-05** | Empacotamento Docker (`INICIAR.bat` / `PARAR.bat`), implantação **Kubernetes** e pilha de **Observabilidade** (OpenTelemetry, Prometheus, Loki, Tempo, Grafana) | Equipe DevOps/Back-end (Vitor) | 24/11/2026 | **Evolutiva** (Implantação e Operação) | Média | **Implementada e Aprovada** |
| **CR-06** | Adequações de **Acessibilidade (WCAG 2.1)** no front-end e formalização documental de **IHC e MCS** | Equipe Back-end / Qualidade (Ian) | 06/12/2026 | **Perfectiva** (Qualidade e Documentação) | Alta | **Em Revisão (PR)** |

---

## 2. Avaliação de Impacto e Fluxo de Aprovação do Comitê CCB

### 2.1 Composição do Comitê de Controle de Mudanças (CCB)

| Papel no CCB | Integrante | Responsabilidade na Deliberação |
|---|---|---|
| **Presidente do CCB / Gerente de Projeto** | Jordana Pinheiro de Moura | Avaliar impacto em cronograma, escopo e entrega final do PI |
| **Representante do Cliente / Patrocinador** | Dr. José Alencar Franco (Clínica GUGOL) | Validar aderência às regras clínicas e impacto operacional |
| **Líderes Técnicos (Back-end & Config)** | Vitor Hugo Pereira Lima e Ian Borges Martins | Avaliar impacto arquitetural, banco de dados, segurança e regressão |
| **Representantes de Interface / Front-end** | Daniel Antônio de Souza Silva e Gabriel Carvalho Santiago | Avaliar impacto em usabilidade, telas e testes |

### 2.2 Fluxo Formal de Aprovação (CCB)

```mermaid
flowchart LR
    A["1. Abertura da CR"] --> B["2. Classificação (Corretiva, Adaptativa, Evolutiva, Perfectiva)"]
    B --> C["3. Análise de Impacto (Técnico, Custo, Prazo, Risco)"]
    C --> D{"4. Deliberação do CCB"}
    D -- "Rejeitada / Adiada" --> E["Registro no backlog futuro (Seção 10.2)"]
    D -- "Aprovada" --> F["5. Execução em Branch (develop / feat/*)"]
    F --> G["6. Testes Unitários e Regressão"]
    G --> H["7. Pull Request e Merge na main"]
    H --> I["8. Auditoria e Atualização da Baseline"]
```

### 2.3 Matriz de Avaliação de Impacto por Change Request

| CR | Impacto Técnico (ICs afetados) | Impacto em Prazo / Risco | Decisão do CCB e Justificativa |
|---|---|---|---|
| **CR-01** | `pom.xml`, `application.properties`, `schema.sql`, `docker-compose.yml` | Baixo impacto no prazo; risco reduzido com inicialização automática via `schema.sql` (`CREATE TABLE IF NOT EXISTS`). | **Aprovada.** PostgreSQL 16 simplificou a persistência em contêiner e alinhou o ambiente local ao Kubernetes. |
| **CR-02** | `resources/static/` (`index.html`, `estilo.css`, `app.js`), `Dockerfile` | Reduziu complexidade de build (eliminou Node/build separado) e acelerou entrega do MVP. | **Aprovada.** Aplicação única Spring Boot entregando API + front-end reduziu falhas de implantação em campo (`INICIAR.bat`). |
| **CR-03** | `Usuario.java`, `Medico.java`, `UsuarioServico.java`, `UsuarioController.java`, `index.html`, `app.js` | Impacto médio (+4 dias); exigiu regras extras de segurança (RD09 e RD10). | **Aprovada.** Essencial para o administrador gerenciar acessos sem expor o banco de dados diretamente. |
| **CR-04** | `HistoricoMedico.java`, `FilaServico.java`, `FilaController.java`, `schema.sql`, `index.html`, `app.js` | Impacto baixo em prazo; mitigou perda de rastreabilidade entre triagem e consulta finalizada. | **Aprovada.** Garantiu atendimento completo ao requisito RNF04 e cálculo real de espera para relatórios. |
| **CR-05** | `Dockerfile`, `docker-compose.yml`, `INICIAR.bat`, `PARAR.bat`, `k8s/*`, `evidencias/*` | Impacto médio em esforço técnico; eliminou risco de erro de ambiente na apresentação ("só precisa do Docker"). | **Aprovada.** Garantiu portabilidade, escalabilidade (2 réplicas no K8s) e monitoramento completo. |
| **CR-06** | `index.html`, `estilo.css`, `docs/IHC.md`, `docs/MCS.md`, `README.md` | Impacto mínimo (sem alteração na API ou banco); risco de regressão funcional próximo de zero. | **Submetida para aprovação via Pull Request.** Melhora conformidade WCAG e completa artefatos de IHC/MCS. |

---

## 3. Controle de Versão e Gestão de Itens de Configuração (ICs)

### 3.1 Política de Versionamento e Branches

- **Ferramenta de SCM:** Git + GitHub (`https://github.com/Vitor-JavaDeveloper/Projeto-Integrador-HealthCare.git`).
- **Estratégia de Branches:**
  - `main`: branch principal estável contendo as entregas integradas e prontas para execução/apresentação.
  - `develop`: branch de integração contínua das partes do projeto.
  - `feat/*` / `docs/*`: branches de trabalho isolado integradas via **Pull Request**.
- **Padrão de Commits:** Conventional Commits (`chore:`, `feat:`, `docs:`, `fix:`), com entrega incremental compilável em 5 etapas (base, modelo/repositórios, serviços, configuração/API REST, interface/testes).
- **Normalização de Fim de Linha (`.gitattributes` e `.gitignore`):** força `CRLF` em scripts `.bat` e exclui artefatos compilados (`target/`), logs e arquivos locais de IDE.

### 3.2 Inventário de Itens de Configuração (ICs)

| ID do IC | Item de Configuração | Localização no Repositório | Versão / Baseline | Responsável |
|---|---|---|---|---|
| **IC-01** | Descritor de Build e Dependências Maven | `HealthCare/codigo/pom.xml` | v2.0 | Vitor Hugo |
| **IC-02** | Script DDL do Banco PostgreSQL | `HealthCare/codigo/src/main/resources/schema.sql` | v2.0 | Vitor Hugo |
| **IC-03** | Configurações de Aplicação | `HealthCare/codigo/src/main/resources/application.properties` | v2.0 | Vitor Hugo |
| **IC-04** | Camada de Domínio e Persistência (`modelo/` e `repositorio/`) | `HealthCare/codigo/src/main/java/br/senai/healthcare/{modelo,repositorio}/` | v2.0 | Gabriel Santiago |
| **IC-05** | Camada de Regras de Negócio (`servico/`) | `HealthCare/codigo/src/main/java/br/senai/healthcare/servico/` | v2.0 | Daniel Antônio |
| **IC-06** | Camada de Segurança, Config e API REST (`config/` e `controle/`) | `HealthCare/codigo/src/main/java/br/senai/healthcare/{config,controle}/` | v2.0 | Ian Borges |
| **IC-07** | Interface Web Front-end (HTML/CSS/JS) | `HealthCare/codigo/src/main/resources/static/` | v2.1 | Jordana Moura / Ian Borges |
| **IC-08** | Suíte de Testes Automatizados | `HealthCare/codigo/src/test/java/br/senai/healthcare/{AvaliacaoN2Test,RegrasTest}.java` | v2.0 | Jordana Moura |
| **IC-09** | Contêineres e Scripts de Execução Windows | `HealthCare/{Dockerfile,docker-compose.yml,INICIAR.bat,PARAR.bat}` | v2.0 | Vitor Hugo |
| **IC-10** | Manifestos Kubernetes e Observabilidade | `k8s/*.yaml` e `k8s/observabilidade/otel-collector.yaml` | v2.0 | Vitor Hugo |
| **IC-11** | Evidências de Execução e Monitoramento | `evidencias/*.png` | v2.0 | Vitor Hugo |
| **IC-12** | Documentação Técnica, IHC e MCS | `README.md`, `HealthCare/LEIA-ME.txt`, `docs/IHC.md`, `docs/MCS.md` | v2.1 | Equipe / Ian Borges |

---

## 4. Processo de Auditoria e Testes de Regressão

### 4.1 Estratégia de Testes de Regressão

Toda alteração nos ICs críticos (regras de fila, validação de CPF, autenticação e controle de acesso) é verificada pela suíte automatizada em **JUnit 5 + Mockito + Spring MockMvc**:

- **`RegrasTest.java` (6 testes unitários):** validação de CPF (dígitos verificadores e sequências inválidas), ordem de prioridade e tempos máximos (RD02/RD03), cálculo proporcional de espera com piso de 1 médico (RD04), marcação de horários por status, autenticação com hash BCrypt e proteção de desativação de administradores (RD09).
- **`AvaliacaoN2Test.java` (testes unitários + integração MockMvc):** cenários `U-01` (funcionamento esperado), `U-02` (sintomas curtos e gravidade inválida), `U-03` (0 médicos livres e Emergência) e `C-01` (fluxo completo de registro de triagem via API REST `POST /api/triagens` e conferência da fila reordenada em `GET /api/fila`).

**Comando padrão de regressão (na pasta `HealthCare/codigo`):**
```bash
mvn test
```

### 4.2 Checklist de Auditoria de Configuração (Baseline v2.1)

| Verificação de Auditoria | Critério | Situação Verificada |
|---|---|---|
| **Integridade da árvore no Git** | Todas as 5 partes integradas sem pastas temporárias (`partes/`, `target/`) no repositório | **Conforme** (`.gitignore` ativo; árvore validada em `develop` e `main`). |
| **Rastreabilidade de commits** | Cada parte vinculada ao respectivo integrante e e-mail GitHub | **Conforme** (commits de `@Vitor-JavaDeveloper`, `@gabrielsantiagosmmv`, `@Danizx007`, `@ianborgesmartins`, `@JoJo-tab`). |
| **Fluxo de integração (Branches/PR)** | Uso de branch de desenvolvimento/feature e Pull Request para revisão | **Conforme após CR-06** (PR `#1` já integrado + PR da branch `feat/ihc-mcs-acessibilidade`). |
| **Alinhamento Documentação × Código** | Requisitos, entidades, rotas REST e tecnologias no documento refletem o código | **Conforme** (revisão v2.1 atualizou PostgreSQL, HTML/CSS/JS, 4 perfis e rotas `/api`). |
| **Execução da regressão pós-mudança** | Rodar `mvn test` em ambiente com Java 17 + Maven (ou Docker) e arquivar log/print | **Pendente de captura no ambiente com JDK/Maven** (o terminal de auditoria atual não possui JDK/Maven instalado; recomenda-se anexar o print do `mvn test` na entrega final). |
