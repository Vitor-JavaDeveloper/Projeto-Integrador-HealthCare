# Documentação de Interação Humano-Computador (IHC) — HealthCare

**Projeto:** HealthCare — Sistema de Controle de Triagem Hospitalar  
**Cliente/Organização:** Clínica Pronto-Socorro GUGOL  
**Versão da Baseline:** 2.1 (`06/12/2026`)  

---

## 1. Análise Contextual e Modelo de Usuário

### 1.1 Análise Contextual

O sistema **HealthCare** opera em ambiente de **pronto-socorro / clínica de atendimento médico de urgência**, caracterizado por:

- **Contexto físico e ambiental:** balcão de recepção (com atendimento simultâneo ao público e ruído ambiente), sala de triagem (com aferição de sinais vitais e relato de sintomas sob estresse), consultórios médicos e estação administrativa.
- **Dispositivos e infraestrutura:** computadores desktop, notebooks ou tablets com resolução mínima de `1280×720` (ou responsivo em telas menores até `900px`), acessando o sistema via navegador web (Chrome, Edge ou Firefox) na rede local (`http://localhost:8088`).
- **Condições operacionais críticas:**
  - Necessidade de resposta rápida (< 2 segundos) e leitura visual imediata da gravidade clínica.
  - Interrupções frequentes durante o atendimento — exigindo persistência de sessão ao recarregar (`localStorage` + `/api/auth/eu`) e atualização automática da fila (a cada 10 segundos).
  - Risco clínico em erros de digitação ou troca de ordem de prioridade — exigindo validação rigorosa de dados (CPF, sintomas obrigatórios, diagnóstico obrigatório) e ordenação automática baseada no protocolo de Manchester.

### 1.2 Modelo de Usuário (Personas e Perfis)

O sistema segmenta permissões, menu lateral e tela inicial em **4 perfis** (`PerfilUsuario`), atendendo diretamente às necessidades de cada ator:

| Perfil | Persona de Referência | Experiência Digital | Objetivos Principais | Restrições e Cuidados de IHC |
|---|---|---|---|---|
| **Recepcionista** | **Carla Mendes** (Recepção de pronto-socorro) | Intermediária; uso intenso de teclado para cadastros rápidos | Cadastrar pacientes com CPF válido, consultar fila e informar previsão de espera, gerenciar disponibilidade médica | Precisa de máscaras automáticas (CPF e telefone), busca instantânea por nome/CPF e quadro de tempo estimado logo na abertura. |
| **Enfermeiro(a)** | **Lucas Ferreira** (Triagem clínica) | Intermediária; trabalha em pé/mesa com foco no paciente | Registrar sintomas e classificar o paciente nos 5 níveis de gravidade sem ambiguidade | Seleção de gravidade deve usar **cor + rótulo textual** (Protocolo de Manchester) e impedir que paciente já ativo entre duplicado na fila. |
| **Médico(a)** | **Dra. Helena Rocha** (Clínica Geral) / **Dr. Rafael Lima** (Pediatria) | Variável (de básica a avançada); foco clínico, pouco tempo por tela | Visualizar o próximo paciente prioritário, consultar histórico anterior, registrar diagnóstico/prescrição e controlar disponibilidade | Abertura direta na **Fila de Atendimento**; bloqueio contra chamar dois pacientes ao mesmo tempo; acesso ao histórico em 1 clique dentro do atendimento. |
| **Administrador** | **José Alencar Franco** (Diretor/Gestor) | Avançada em ferramentas de gestão | Acompanhar métricas de espera e volume de atendimentos, exportar relatórios em PDF e gerenciar contas/senhas de funcionários | Abertura direta em **Relatórios**; proteção contra desativar a própria conta ou o último administrador ativo. |

---

## 2. Modelagem de Tarefas e Projeto de Diálogo

### 2.1 Modelagem Hierárquica de Tarefas (HTA)

O fluxo principal do sistema segue uma cadeia sequencial e interdependente de tarefas entre os perfis, da chegada do paciente até o registro no histórico médico:

```mermaid
flowchart TD
    T0["0. Gerir Atendimento na Clínica (HealthCare)"]
    T1["1. Autenticar Usuário (RF06)"]
    T2["2. Cadastrar Paciente (RF01)"]
    T3["3. Realizar Triagem (RF03)"]
    T4["4. Gerir Fila de Prioridade (RF04)"]
    T5["5. Realizar Atendimento Médico (RF10)"]
    T6["6. Administrar Sistema (RF08 / RF09)"]

    T0 --> T1
    T0 --> T2
    T0 --> T3
    T0 --> T4
    T0 --> T5
    T0 --> T6

    T2 --> T2a["2.1 Validar CPF e dados obrigatórios"]
    T2 --> T2b["2.2 Consultar paciente por nome/CPF"]

    T3 --> T3a["3.1 Selecionar paciente cadastrado"]
    T3 --> T3b["3.2 Descrever sintomas e sinais"]
    T3 --> T3c["3.3 Classificar gravidade (5 níveis)"]
    T3 --> T3d["3.4 Inserir automaticamente na fila"]

    T5 --> T5a["5.1 Chamar próximo paciente prioritário"]
    T5 --> T5b["5.2 Consultar histórico e triagem (RF05)"]
    T5 --> T5c["5.3 Registrar diagnóstico e prescrição"]
    T5 --> T5d["5.4 Finalizar e liberar médico / ou Cancelar"]
```

### 2.2 Projeto de Diálogo e Navegação

O diálogo da interface (`index.html` + `app.js`) é implementado como uma **Single-Page Application (SPA)** baseada em rotas por hash (`#fila`, `#cadastro-paciente`, `#cadastro-medico`, `#triagem`, `#historico`, `#atendimento/{id}`, `#usuarios`, `#relatorios`), garantindo que os botões *Voltar/Avançar* e *F5* do navegador preservem o contexto.

```mermaid
stateDiagram-v2
    [*] --> Login
    Login --> Fila : "Médico (telaInicial)"
    Login --> CadastroPaciente : "Recepcionista (telaInicial)"
    Login --> Triagem : "Enfermeiro (telaInicial)"
    Login --> Relatorios : "Administrador (telaInicial)"

    CadastroPaciente --> Fila : "Menu lateral"
    Triagem --> Fila : "Menu lateral"
    Fila --> Atendimento : "Médico clica em Chamar / Atender"
    Fila --> Historico : "Médico/Admin clica em Histórico"
    Atendimento --> Historico : "Link ver histórico médico"
    Atendimento --> Fila : "Finalizar consulta ou Cancelar atendimento"
    Relatorios --> Usuarios : "Admin via Menu lateral"
```

**Regras de Diálogo Implementadas:**
- **Iniciativa mista controlada por perfil:** apenas as rotas e botões permitidos pelo perfil do usuário (`data-perfis` e montagem dinâmica de `MENU`) são exibidos.
- **Feedback imediato de estado:** toda operação exibe um banner de retorno (`#aviso` com sucesso em verde ou erro em vermelho por 5 segundos) e atualiza a tabela automaticamente.
- **Prevenção e recuperação de erros em formulários:** `novalidate` personalizado via API (`TratadorDeErros` retorna `{ erro, campos }`), destacando o campo exato com borda vermelha (`.invalido`) + mensagem específica logo abaixo (`small.erro`), e removendo o destaque assim que o usuário edita o campo (`limparCampo`).
- **Diálogo de confirmação em ações irreversíveis/críticas:** retirar paciente da fila (`cancelar`), cancelar atendimento em curso (`btnCancelarAtendimento`) e desativar/reativar usuário (`alternarAtivoUsuario`) exigem confirmação explícita via `confirm()`.

---

## 3. Prototipação e Apresentação Visual (Baixa, Média e Alta Fidelidade)

A evolução visual do HealthCare ocorreu em três níveis de fidelidade:

1. **Baixa Fidelidade (Conceituação / Esboço):**
   - Definição dos fluxos centrais em grade simples (Login centralizado, layout com barra lateral fixa à esquerda e área de conteúdo à direita), validando a separação entre cadastro, triagem, fila e histórico.
2. **Média Fidelidade (Wireframes Estruturais no Figma):**
   - Estruturação dos formulários em duas colunas (`.grade`), posicionamento do painel de **Tempo médio de espera estimado** no topo da Fila e divisão da tela de Triagem em duas áreas (sintomas à esquerda e seletor de gravidade à direita).
   - *Nota:* Durante a implementação, foram acrescentadas 4 telas além do protótipo inicial (Médicos, Atendimento, Usuários e Relatórios) para cobrir o ciclo completo da clínica.
3. **Alta Fidelidade (Protótipo Final e Interface Implementada):**
   - Aplicação da paleta hospitalar limpa (fundo `#f6f8fb`, cartões brancos `#ffffff`, ação primária azul `#0284c7` e semântica de cores do Protocolo de Manchester).
   - As capturas das telas finais em alta fidelidade estão documentadas nas **Figuras 6 a 14** do documento principal (*HealthCare - Sistema de Controle de Triagem Hospitalar*, Seção 8) e correspondem diretamente aos arquivos `HealthCare/codigo/src/main/resources/static/index.html` e `css/estilo.css`.

*(Observação de transparência: as telas finais em alta fidelidade estão presentes no PDF principal e no código; caso a banca exija também os arquivos/prints brutos dos rascunhos de baixa e média fidelidade do Figma, eles devem ser exportados pelo UX/UI Designer e anexados à pasta de entrega.)*

---

## 4. Aplicação das 10 Heurísticas de Nielsen

| # | Heurística de Nielsen | Como é aplicada no HealthCare |
|---|---|---|
| **1** | **Visibilidade do status do sistema** | Barra lateral marca a tela ativa (`.ativo`); fila atualiza a cada 10s e mostra posição, situação (`Aguardando` / `Em atendimento` + médico), tempo esperando em minutos e destaque em vermelho (`.atrasado`) quando excede o tempo máximo; banner `#aviso` confirma toda ação. |
| **2** | **Correspondência entre o sistema e o mundo real** | Uso de vocabulário hospitalar real (`CRM`, `COREN`, `Prescrição`, `Diagnóstico`), formato de data/CPF/telefone brasileiro (`dd/mm/aaaa`, `000.000.000-00`) e os 5 níveis oficiais do **Protocolo de Manchester** com suas cores padrão. |
| **3** | **Controle e liberdade do usuário** | Botões `Cancelar` (reset de formulário), `Cancelar atendimento` (retira sem gravar consulta falsa), `Retirar` da fila, `Sair do Sistema` e suporte ao botão Voltar do navegador via rotas `#hash`. |
| **4** | **Consistência e padrões** | Todos os formulários seguem o mesmo padrão de cartão branco, rótulo acima do campo, asterisco `*` para obrigatório, botões alinhados à direita (`.acoes`) com ação primária em azul e destrutiva em vermelho (`.perigo`). |
| **5** | **Prevenção de erros** | Máscaras automáticas de CPF e telefone (`data-mascara`), bloqueio de dupla entrada na fila (RD05), bloqueio de chamada simultânea por médico, bloqueio contra desativação do próprio usuário ou do último admin (RD09) e campo de perfil travado na edição. |
| **6** | **Reconhecimento em vez de memorização** | Listas suspensas populadas automaticamente (`selectPaciente`, `selectMedico`, `selectHistorico`, `selectMedicoSemAcesso`), quadro resumo com a legenda e tempos máximos de referência visíveis na própria fila e dica de usuários de teste na tela de login. |
| **7** | **Flexibilidade e eficiência de uso** | Cada perfil abre diretamente na sua tela de trabalho principal; médico tem atalho de **Chamar próximo paciente** em 1 clique; busca instantânea de pacientes enquanto digita (`input` em `#buscaPaciente`); filtro `Somente disponíveis` para médicos. |
| **8** | **Estética e design minimalista** | Interface limpa sem poluição visual; menu lateral oculta telas fora do perfil do usuário; campos específicos de perfil na tela de Usuários só aparecem dinamicamente quando o perfil correspondente é selecionado (`atualizarCamposPerfil()`). |
| **9** | **Ajudar usuários a reconhecer, diagnosticar e recuperar erros** | Mensagens claras e específicas em português vindas da API (`"Este CPF já está cadastrado."`, `"Usuário ou senha incorretos."`), com destaque visual vermelho no campo exato e texto explicativo logo abaixo (`small.erro`). |
| **10** | **Ajuda e documentação** | Placeholders instrutivos em todos os campos (`Ex: Clínica Geral`, `Mínimo 6 caracteres`), textos explicativos sob o título de cada seção (`.sub`), manual `HealthCare/LEIA-ME.txt` e documentação completa com usuários de demonstração. |

---

## 5. Acessibilidade (WCAG 2.1)

### 5.1 Práticas implementadas no código (`index.html` e `estilo.css`)

- **Idioma e viewport declarados:** `<html lang="pt-BR">` e `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- **Estrutura semântica e navegação por teclado:** uso de `<aside>`, `<nav aria-label="Menu principal">`, `<main id="conteudoPrincipal" tabindex="-1">`, `<section>`, `<table>`/`<thead>` e link de salto rápido (`.skip-link` — *"Pular para o conteúdo principal"*).
- **Indicador de foco visível:** estilos `:focus-visible` definidos para botões, links, inputs, selects e textareas, garantindo navegação completa via teclado (`Tab` / `Shift+Tab`).
- **Rótulos e associação explícita:** todos os campos de formulário estão associados a `<label>` e controles independentes (`#buscaPaciente`, `#selectHistorico`, datas de relatório) possuem `aria-label` descritivo.
- **Feedback para leitores de tela (`ARIA`):**
  - Banner `#aviso` com `role="status"` e `aria-live="polite"`.
  - Erro de login `#erroLogin` com `role="alert"` e `aria-live="assertive"`.
  - Ícone puramente decorativo (`♡`) marcado com `aria-hidden="true"`.
  - Grupo de gravidade na triagem marcado com `role="radiogroup"` e `aria-labelledby`.
- **Independência de cor para daltonismo:** todas as classificações de gravidade (`.badge` e `.radio`) exibem **sempre o nome textual junto da cor**, nunca dependendo apenas da cor para transmitir a prioridade clínica.
- **Contraste de cores (WCAG AA):** ajuste das cores secundárias de texto (`.dica`, `.vazio`, `.g-URGENTE`) para garantir contraste adequado sobre fundo claro.
