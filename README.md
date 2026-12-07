# HealthCare — Sistema de Controle de Triagem Hospitalar

Sistema web de controle de triagem hospitalar (**HealthCare**) desenvolvido em **Java 17 (Spring Boot 3.3.5)**, **PostgreSQL 16** e front-end em **HTML, CSS e JavaScript**, empacotado com **Docker / Docker Compose** e implantado em cluster **Kubernetes (Minikube)** com pilha completa de observabilidade (Métricas, Logs e Traces).

---

## Como Executar Localmente (Windows + Docker Desktop)

1. Instale e abra o **Docker Desktop** (único pré-requisito; Java, Maven e PostgreSQL rodam dentro dos contêineres).
2. Execute `HealthCare/INICIAR.bat`. Na primeira execução o build e o download das imagens levam de 3 a 10 minutos; nas seguintes, cerca de 20 segundos.
3. O sistema abre automaticamente em **http://localhost:8088**.
4. Para encerrar, execute `HealthCare/PARAR.bat` (ou use a opção `7` no painel do script). Consulte também `HealthCare/LEIA-ME.txt`.

**Usuários de demonstração (criados automaticamente na inicialização):**
- `admin` / `admin123` (Administrador)
- `recepcao` / `recepcao123` (Recepcionista)
- `enfermeiro` / `enfermeiro123` (Enfermeiro)
- `medico` / `medico123` (Médico)

---

## Arquitetura da Solução (Kubernetes e Observabilidade)

* **Aplicação (`healthcare-app`):** Deployment com 2 réplicas na porta `8088`, instrumentado com OpenTelemetry Java Agent.
* **Banco de Dados (`postgres`):** Deployment PostgreSQL 16 na porta `5432`, isolado via `ClusterIP` e volume persistente de `1 GiB`.
* **Exposição (`app-service`):** Service `NodePort` expondo o front-end e API REST `/api`.
* **Observabilidade (`monitoring`):**
  * **OpenTelemetry Collector:** Recebe telemetria OTLP (`4317`/`4318`) e exporta traces para o Tempo.
  * **Prometheus:** Coleta de métricas de infraestrutura, pods e JVM.
  * **Loki & Promtail:** Agregação e consulta centralizada de logs dos contêineres.
  * **Tempo:** Rastreamento distribuído (*Distributed Tracing*) de requisições HTTP e consultas SQL.
  * **Grafana:** Visualização unificada de métricas, logs e traces.

---

## Estrutura do Repositório

```text
├── HealthCare/
│   ├── INICIAR.bat / PARAR.bat / LEIA-ME.txt / docker-compose.yml
│   └── codigo/
│       ├── Dockerfile
│       ├── pom.xml
│       └── src/
│           ├── main/java/br/senai/healthcare/
│           │   ├── modelo/       (entidades JPA e enumerações)
│           │   ├── repositorio/  (interfaces Spring Data JPA)
│           │   ├── servico/      (regras de negócio)
│           │   ├── controle/     (controllers REST e TratadorDeErros)
│           │   └── config/       (segurança por token/perfil e DadosIniciais)
│           ├── main/resources/
│           │   ├── schema.sql / application.properties
│           │   └── static/       (interface web: index.html, css/, js/)
│           └── test/java/br/senai/healthcare/
│               ├── AvaliacaoN2Test.java
│               └── RegrasTest.java
├── k8s/
│   ├── app-deployment.yaml / app-service.yaml
│   ├── banco-deployment.yaml / banco-service.yaml
│   └── observabilidade/otel-collector.yaml
├── evidencias/
│   ├── 01-aplicacao-navegador.png
│   ├── 02-kubectl-get-pods.png
│   ├── 03-grafana-prometheus.png
│   ├── 04-grafana-loki.png
│   └── 05-grafana-tempo.png
├── docs/
│   ├── IHC.md                    (Análise Contextual, Personas, Tarefas/Diálogo, Nielsen e Acessibilidade)
│   └── MCS.md                    (Change Requests, CCB, Itens de Configuração e Auditoria)
└── README.md
```

---

## Documentação de IHC e MCS

- **[Documentação de IHC](docs/IHC.md):** Análise Contextual, Modelo de Usuário (Personas), Modelagem de Tarefas (HTA), Projeto de Diálogo, Prototipação, 10 Heurísticas de Nielsen e Acessibilidade (WCAG 2.1).
- **[Documentação de MCS](docs/MCS.md):** Registro e Classificação de Solicitações de Mudança (6 Change Requests), Avaliação de Impacto e Fluxo do Comitê CCB, Inventário de Itens de Configuração (ICs) e Checklist de Auditoria e Regressão.

---

## Testes Automatizados (Regressão e Avaliação N2)

Os testes automatizados foram implementados em Java 17 utilizando **JUnit 5**, **Mockito** e **Spring MockMvc** nas classes:
- `HealthCare/codigo/src/test/java/br/senai/healthcare/AvaliacaoN2Test.java` (testes unitários e de integração da API REST)
- `HealthCare/codigo/src/test/java/br/senai/healthcare/RegrasTest.java` (testes unitários das regras de domínio)

### Pré-requisitos
* **Java JDK 17+**
* **Apache Maven 3.8+**

### Como executar os testes
```bash
cd HealthCare/codigo
mvn test
```
