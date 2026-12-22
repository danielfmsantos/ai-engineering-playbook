# Registo de decisões — AI Engineering Playbook

**Estado:** 34 decisões `Approved`: Camada 00 (6), Camada 01 (6), Camada 02 (8), Camada 03 (7) e Camada 04 (7). Auditoria transversal e validação prática pendentes.

## Índice

| ID | Tema | Decisão | Estado |
| --- | --- | --- | --- |
| DEC-00-001 | Entrevista | Híbrida e adaptativa | Approved |
| DEC-00-002 | Descoberta | Proporcional ao risco e complexidade | Approved |
| DEC-00-003 | Toolbox | Contextual e adaptativa | Approved |
| DEC-00-004 | Engenharia | Avaliação híbrida de complexidade | Approved |
| DEC-00-005 | Documentação | Adaptativa com núcleo obrigatório | Approved |
| DEC-00-006 | Quality gates | Checklists híbridas e proporcionais | Approved |
| DEC-01-001 | Agentes | Specialized Agent Architecture | Approved |
| DEC-01-002 | Autonomia | Risk-Based Bounded Autonomy | Approved |
| DEC-01-003 | Instruções | Governed Instruction Hierarchy | Approved |
| DEC-01-004 | Alterações | Proportional Change Control | Approved |
| DEC-01-005 | Contexto | Governed Knowledge & Context Handoff | Approved |
| DEC-01-006 | Verificação | Distributed Verification & Centralized Governance | Approved |
| DEC-02-001 | Engenharia | Universal Core + Stack-Specific Standards | Approved |
| DEC-02-002 | Arquitetura | Architecture Principles + Adaptive Profiles | Approved |
| DEC-02-003 | Tecnologia | Adaptive & Version-Aware Technology Profiles | Approved |
| DEC-02-004 | Dados | Contract-First & Risk-Based Data Engineering | Approved |
| DEC-02-005 | Segurança | Security Baseline + Risk-Adaptive Controls | Approved |
| DEC-02-006 | UI/UX | Governed Design System + Adaptive UI Standards | Approved |
| DEC-02-007 | Qualidade | Risk-Based Quality Engineering | Approved |
| DEC-02-008 | Compliance | Adaptive Engineering Compliance Framework | Approved |
| DEC-03-001 | Execução | Hybrid Role-Based Execution | Approved |
| DEC-03-002 | Lifecycle | Adaptive State-Driven Lifecycle + Governed Handoffs | Approved |
| DEC-03-003 | Capacidades | Capability-Based Adaptive Activation | Approved |
| DEC-03-004 | Skills | Modular Governed Skills + Progressive Disclosure | Approved |
| DEC-03-005 | Task Contract | Adaptive Contract-Driven Prompting | Approved |
| DEC-03-006 | Orquestração | Adaptive Dependency-Aware Orchestration | Approved |
| DEC-03-007 | Verificação operacional | Adaptive Evidence-Based Workflow Verification | Approved |
| DEC-04-001 | Testes | Adaptive Risk-Based Validation Strategy | Approved |
| DEC-04-002 | Revisão | Adaptive Risk-Based Code Review | Approved |
| DEC-04-003 | Automação | Adaptive Capability-Based Quality Automation | Approved |
| DEC-04-004 | CI/CD e ambientes | Adaptive Environment-Aware CI/CD | Approved |
| DEC-04-005 | Releases | Adaptive Risk-Based Release Governance | Approved |
| DEC-04-006 | Recuperação | Adaptive Risk-Based Regression & Recovery | Approved |
| DEC-04-007 | Delivery assurance | Adaptive Evidence-Based Delivery Assurance | Approved |

## DEC-00-001 — Hybrid Interview

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** é necessário descobrir requisitos sem tornar o início do projeto num questionário extenso.
- **Alternativas consideradas:** entrevista por blocos de perguntas; uma pergunta de cada vez; entrevista híbrida.
- **Decisão:** adotar **entrevista híbrida**: uma pergunta por vez para decisões críticas e grupos pequenos para assuntos relacionados.
- **Justificação:** equilíbrio entre orientação, profundidade e eficiência.
- **Consequências:** o agente adapta o ritmo, reutiliza respostas e documenta decisões relevantes; não aplica questionários inflexíveis.

## DEC-00-002 — Risk-Based Discovery

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** diferentes projetos exigem níveis distintos de descoberta.
- **Alternativas consideradas:** descoberta sempre completa; descoberta proporcional ao risco.
- **Decisão:** ajustar a profundidade da descoberta à **complexidade e criticidade**.
- **Justificação:** evitar sobrecarga sem ignorar requisitos essenciais.
- **Consequências:** objetivo, âmbito e critérios de aceitação devem estar definidos; questões críticas não podem ficar ignoradas; questões não bloqueantes podem ser adiadas e identificadas.

## DEC-00-003 — Contextual & Adaptive Toolbox

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** apoiar escolhas sem obrigar o utilizador a percorrer todas as opções.
- **Alternativas consideradas:** catálogo explícito; toolbox contextual; contextual com revisão final obrigatória.
- **Decisão:** utilizar **toolbox contextual e adaptativa**, ativando apenas categorias relevantes.
- **Justificação:** decisões relevantes recebem orientação sem introduzir passos ou tecnologias desnecessários.
- **Consequências:** o agente compara alternativas, recomenda e justifica; o catálogo completo pode ser consultado a pedido; decisões aprovadas persistem até revisão justificada.

## DEC-00-004 — Hybrid Engineering Complexity Assessment

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** evitar construir um sistema excessivamente complexo para uma necessidade simples.
- **Alternativas consideradas:** níveis formais rígidos; apenas princípios orientadores; avaliação híbrida.
- **Decisão:** usar um **nível indicativo** de engenharia combinado com avaliação **individual** de cada decisão.
- **Justificação:** simplicidade proporcional sem comprometer áreas críticas.
- **Consequências:** não impor stacks ou camadas por nível; justificar complexidade adicional; aplicar KISS, YAGNI, DRY e evolução deliberada.

## DEC-00-005 — Adaptive Documentation & Traceability

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** preservar decisões e requisitos sem multiplicar ficheiros desnecessários.
- **Alternativas consideradas:** estrutura fixa; documentação adaptativa com núcleo obrigatório; documentação mínima por defeito.
- **Decisão:** adotar **documentação adaptativa com núcleo obrigatório**.
- **Justificação:** continuidade entre agentes e projetos, com esforço documental proporcional.
- **Consequências:** manter objetivo, âmbito, requisitos, decisões e aceitação versionados; usar documentação Lightweight, Standard ou Extended quando adequado; avaliar atualizações em cada mudança relevante; rastrear requisitos significativos até testes/evidências.

## DEC-00-006 — Hybrid & Risk-Based Quality Gates

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** garantir que o agente cumpre as regras e apresenta evidências reais.
- **Alternativas consideradas:** checklists manuais; híbridas e proporcionais; gates rígidos em todas as fases.
- **Decisão:** adotar **checklists híbridas e proporcionais**, automatizando verificações quando viável e mantendo aprovação humana nas decisões críticas.
- **Justificação:** rigor verificável sem burocracia excessiva.
- **Consequências:** critérios objetivos, aplicabilidade e evidências; `Passed`, `Failed`, `Blocked/Not Run`, `Not Applicable`; verificações não executadas não podem contar como aprovadas; falhas bloqueantes impedem o avanço salvo exceção permitida, expressa e documentada.

## DEC-01-001 — Specialized Agent Architecture

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** papéis diferentes exigem conhecimento especializado e revisão independente quando adequada.
- **Alternativas consideradas:** Single Agent; Specialized Agents; Hybrid Role-Based Model.
- **Decisão:** adotar **agentes especializados** (Orchestrator para coordenação; Analyst, Architect, Developer, Code Reviewer, QA Engineer e UX Reviewer conforme aplicável).
- **Justificação:** responsabilidades explícitas, especialização e redução de avaliações feitas apenas pelo autor da mudança.
- **Consequências:** ativação seletiva dos papéis; o Developer não declara uma auto-revisão como revisão independente. Uma ferramenta sem multiagentes deve reconhecer a limitação; não simular revisores independentes.

## DEC-01-002 — Risk-Based Bounded Autonomy

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** permitir execução fluida sem entregar controlo sobre âmbito, risco ou decisões de produto.
- **Alternativas consideradas:** Supervised Execution; Risk-Based Bounded Autonomy; Extended Autonomy.
- **Decisão:** autonomia operacional **dentro do âmbito e da autorização**, proporcionada ao risco e à reversibilidade.
- **Justificação:** reduzir interrupções sem permitir decisões consequenciais não autorizadas.
- **Consequências:** leitura, análise, testes e correções locais dentro da autorização; mudanças estruturais, de âmbito, de contratos relevantes, ações destrutivas ou riscos elevados exigem aprovação adequada. O Orchestrator não substitui a autoridade do utilizador.

## DEC-01-003 — Governed Instruction Hierarchy

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** vários agentes, prompts e ficheiros podem conter instruções diferentes.
- **Alternativas consideradas:** Strict Hierarchy; Governed Hierarchy with Conflict Resolution; Project-First Flexible Hierarchy.
- **Decisão:** aplicar uma hierarquia de **autoridade, aplicabilidade e especificidade**, com fonte canónica e resolução controlada de conflitos.
- **Justificação:** evitar overrides silenciosos sem impedir a evolução deliberada das decisões.
- **Consequências:** consultar decisões aprovadas; detetar, verificar, avaliar, escalar e documentar conflitos. Instruções da plataforma e segurança prevalecem sobre regras do repositório. Nova aprovação explícita pode substituir decisão antiga com registo e histórico.

## DEC-01-004 — Proportional Change Control

- **Data:** 2026-12-18
- **Estado:** Approved
- **Contexto:** alterações não solicitadas podem causar regressões e dificultar revisões.
- **Alternativas consideradas:** Strict Change Control; Proportional Change Control; Outcome-Based Change Control.
- **Decisão:** implementar alterações necessárias dentro do **âmbito aprovado**; avaliar e escalar mudanças materiais ou de risco.
- **Justificação:** preservar comportamento e limitar diffs ao necessário sem bloquear correções de suporte seguras.
- **Consequências:** não efetuar refactoring oportunista; alterações independentes são propostas à parte; impacto de mudanças significativas deve ser avaliado. Minimal Diff significa alteração mínima **correta e sustentável**, não poucas linhas a qualquer custo.

## DEC-01-005 — Governed Knowledge & Context Handoff

- **Data:** 2026-12-19
- **Estado:** Approved
- **Contexto:** diferentes agentes e sessões precisam de conhecimento consistente e atual.
- **Alternativas consideradas:** Centralized Knowledge Base; Governed Knowledge & Context Handoff; Full Context Synchronization.
- **Decisão:** documentação versionada como fonte de verdade, com **Agent Context Packages**, handoffs rastreáveis e checkpoints proporcionais.
- **Justificação:** continuidade entre agentes sem duplicar todo o conhecimento em cada prompt.
- **Consequências:** distinguir conhecimento permanente de contexto de tarefa; transmitir o mínimo relevante com referências e versões; confirmar contexto quando necessário; handoffs não se tornam fontes de verdade paralelas. Não depender apenas da memória do agente.

## DEC-01-006 — Distributed Verification & Centralized Governance

- **Data:** 2026-12-19
- **Estado:** Approved
- **Contexto:** é necessário demonstrar conformidade dos especialistas e controlar a passagem de fases.
- **Alternativas consideradas:** Centralized Governance Review; Distributed Verification & Centralized Governance; Strict Independent Governance.
- **Decisão:** cada especialista verifica o seu domínio, o Orchestrator agrega evidências e controla os gates; o utilizador conserva aprovações reservadas.
- **Justificação:** responsabilidade verificável com menor dependência de uma única autoavaliação.
- **Consequências:** checklists globais e por papel, verificações objetivas, revisão independente quando exigida, gates proporcionais e relatório de governação. `Blocked/Not Run` não equivale a `Passed`; não ultrapassar controlos bloqueantes sem uma exceção admissível, expressa e documentada.

## DEC-02-001 — Universal Core + Stack-Specific Standards

- **Data:** 2026-12-19
- **Estado:** Approved
- **Contexto:** código de tecnologias diferentes exige qualidade consistente sem imposição de convenções idênticas.
- **Alternativas consideradas:** Universal Standards; Universal Core + Stack-Specific Standards; Project-Defined Standards.
- **Decisão:** núcleo universal obrigatório de princípios de qualidade, complementado por perfis tecnológicos pertinentes.
- **Justificação:** consistência transversal com regras idiomáticas e adaptativas por stack.
- **Consequências:** privilegiar legibilidade, KISS, YAGNI, DRY sensato, separação de responsabilidades, erros tratados, manutenção e testabilidade; SOLID quando adequado ao paradigma. Nenhuma tecnologia fica obrigatória.

## DEC-02-002 — Architecture Principles + Adaptive Profiles

- **Data:** 2026-12-20
- **Estado:** Approved
- **Contexto:** arquiteturas rígidas introduzem complexidade que pode não corresponder aos requisitos.
- **Alternativas consideradas:** Standard Architecture Templates; Architecture Principles + Adaptive Profiles; Fully Project-Driven Architecture.
- **Decisão:** arquitetura baseada em princípios universais e perfis adaptativos selecionados conforme o contexto.
- **Justificação:** estrutura adequada ao problema, com coesão, limites claros e dependências justificadas.
- **Consequências:** arquitetura segue requisitos; evitar camadas e abstrações especulativas; preservar arquitetura existente aprovada. Mudanças materiais exigem impacto e autorização; documentação proporcional.

## DEC-02-003 — Adaptive & Version-Aware Technology Profiles

- **Data:** 2026-12-20
- **Estado:** Approved
- **Contexto:** práticas de linguagens/frameworks variam entre versões e projetos.
- **Alternativas consideradas:** Prescriptive Technology Standards; Adaptive & Version-Aware Technology Profiles; Minimal Technology Guidelines.
- **Decisão:** perfis de tecnologia reutilizáveis, verificáveis, idiomáticos e conscientes da versão efetiva do projeto.
- **Justificação:** preservar compatibilidade, manutenção e qualidade sem impor upgrades ou dependências.
- **Consequências:** consultar versões suportadas e fontes relevantes; não mudar a stack sem justificação e aprovação aplicável; permitir exceções documentadas. Perfis específicos são criados e aprovados quando necessários, não por antecipação.

## DEC-02-004 — Contract-First & Risk-Based Data Engineering

- **Data:** 2026-12-20
- **Estado:** Approved
- **Contexto:** persistência e integrações podem criar incompatibilidades, perda de dados e complexidade indevida.
- **Alternativas consideradas:** Prescriptive Data & API Standards; Contract-First & Risk-Based Data Engineering; Lightweight Project-Driven Data Standards.
- **Decisão:** escolher persistência pelos requisitos; explicitar contratos nas fronteiras relevantes; gerir integridade, compatibilidade e migrações segundo o risco.
- **Justificação:** sistemas fiáveis e interoperáveis com documentação e implementação proporcionais.
- **Consequências:** nenhuma base de dados/API é obrigatória; validar entradas, definir formatos/erros, controlar migrações e proteger dados; ações destrutivas exigem análise, salvaguardas e aprovação aplicável.

## DEC-02-005 — Security Baseline + Risk-Adaptive Controls

- **Data:** 2026-12-20
- **Estado:** Approved
- **Contexto:** projetos de dimensões diferentes partilham princípios de segurança, mas não justificam todos o mesmo nível de controlos.
- **Alternativas consideradas:** Strict Security & Reliability Framework; Security Baseline + Risk-Adaptive Controls; Project-Driven Security & Reliability.
- **Decisão:** baseline de segurança e fiabilidade aplicável a todos os projetos, reforçada conforme sensibilidade, exposição, criticidade e risco.
- **Justificação:** segurança essencial sem infraestrutura ou processos desproporcionais.
- **Consequências:** validar fronteiras de confiança, proteger segredos, privilégios mínimos, dependências, erros e recuperação; implementar autenticação/autorização quando necessário e no local adequado; riscos relevantes não são ignorados nem aceites unilateralmente pelo agente.

## DEC-02-006 — Governed Design System + Adaptive UI Standards

- **Data:** 2026-12-20
- **Estado:** Approved
- **Contexto:** agentes diferentes podem produzir páginas visual e funcionalmente inconsistentes.
- **Alternativas consideradas:** Strict Design System Enforcement; Governed Design System + Adaptive UI Standards; Project-Defined UI Conventions.
- **Decisão:** identidade e componentes de UI governados, acessibilidade integrada e padrões visuais/comportamentais proporcionais ao projeto.
- **Justificação:** uma linguagem visual por produto sem impor biblioteca formal a projetos pequenos.
- **Consequências:** reutilizar componentes existentes; tokens semânticos quando úteis; respeitar layouts aprovados, UX, estados e acessibilidade; mudanças visuais relevantes exigem autorização e validação efetiva.

## DEC-02-007 — Risk-Based Quality Engineering

- **Data:** 2026-12-20
- **Estado:** Approved
- **Contexto:** qualidade não se resume a número de testes ou cobertura.
- **Alternativas consideradas:** Comprehensive Quality Enforcement; Risk-Based Quality Engineering; Lightweight Quality Practices.
- **Decisão:** testes, regressões, observabilidade e manutenção orientados pelos requisitos e riscos, com evidência real.
- **Justificação:** confiança demonstrável no comportamento sem métricas ou ferramentas impostas arbitrariamente.
- **Consequências:** testes determinísticos, orientados a comportamento; cobertura como indicador, não prova; logging/métricas/tracing apenas quando necessários; dívida técnica não autoriza mudanças fora do âmbito; distinguir Implemented, Verified, Approved e Delivered.

## DEC-02-008 — Adaptive Engineering Compliance Framework

- **Data:** 2026-12-20
- **Estado:** Approved
- **Contexto:** standards devem traduzir-se em verificações objetivas sem criar gates duplicados.
- **Alternativas consideradas:** Strict Engineering Compliance; Adaptive Engineering Compliance Framework; Lightweight Engineering Review.
- **Decisão:** checklist modular de núcleo universal, controlos por stack e controlos contextuais integrados nos gates existentes.
- **Justificação:** aplicar apenas o que é relevante, com severidade e evidência proporcionais.
- **Consequências:** cada controlo possui ID, fonte, aplicabilidade, severidade, validação, evidência e responsável; `Not Run` não é `Passed`; resultados informam GATE-01 a GATE-04 da Camada 01 sem duplicar gates.

## DEC-03-001 — Hybrid Role-Based Execution

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** papéis especializados precisam de execução eficaz em ferramentas monoagente e multiagente sem impor infraestrutura.
- **Alternativas consideradas:** Sequential Agent Execution; Hybrid Role-Based Execution; Native Multi-Agent Orchestration.
- **Decisão:** ativar seletivamente papéis especializados conforme âmbito, risco e capacidades disponíveis; execução sequencial ou multiagente quando suportada e autorizada.
- **Justificação:** especialização por responsabilidade, com execução proporcional e portabilidade entre ferramentas.
- **Consequências:** usar papéis aprovados da Camada 01; suportar modos PLAN_ONLY, IMPLEMENT, REVIEW e VALIDATE conforme autorização; partilhar contexto pertinente. Auto-revisão nunca se apresenta como revisão independente. Nenhuma ferramenta, fornecedor ou infraestrutura multiagente é obrigatória.

## DEC-03-002 — Adaptive State-Driven Lifecycle + Governed Handoffs

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** tarefas atravessam etapas, sessões e agentes sem poder perder contexto nem ignorar aprovações.
- **Alternativas consideradas:** Strict Sequential Lifecycle; Adaptive State-Driven Lifecycle + Governed Handoffs; Event-Driven Agent Workflow.
- **Decisão:** ciclo de vida por estados e transições proporcionais, reentrada controlada e handoffs quando a continuidade o exigir.
- **Justificação:** progressão rastreável sem uma máquina de workflows obrigatória ou relatório por interação.
- **Consequências:** estados de referência Requested, Planning, Ready, In Progress, Blocked, Verifying, Reviewing, Awaiting Approval, Delivered e Cancelled; Blocked conserva a fase de origem. Reutilizar os GATE-01 a GATE-04 existentes e os Agent Context/Handoff da DEC-01-005. Testes e resultados têm estados próprios: Passed/Failed/Blocked-Not Run/Not Applicable. Escalar mudanças de âmbito.

## DEC-03-003 — Capability-Based Adaptive Activation

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** diferentes ambientes oferecem ferramentas distintas; disponibilidade técnica não significa necessidade ou autorização.
- **Alternativas consideradas:** Static Tool Registry; Capability-Based Adaptive Activation; Fully Dynamic Tool Discovery & Orchestration.
- **Decisão:** identificar primeiro a capacidade, depois selecionar um provider disponível, compatível, simples e autorizado, validando resultados.
- **Justificação:** portabilidade e mínimo necessário, sem instalações especulativas nem acoplamento prematuro.
- **Consequências:** catálogo de capacidades com entradas, saídas, providers, pré-requisitos, permissões, risco, verificação e fallback. Ativar apenas o necessário; avaliar read/write/external/destructive pelos efeitos reais; não confundir ferramentas disponíveis com operações autorizadas. Degradação segura: não alegar verificações não efetuadas. Complementa a DEC-00-003 (apoio à decisão), não a duplica.

## DEC-03-004 — Modular Governed Skills + Progressive Disclosure

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** procedimentos reutilizáveis devem estar disponíveis sem repetir standards ou carregar instruções irrelevantes.
- **Alternativas consideradas:** Centralized Agent Instructions; Modular Governed Skills + Progressive Disclosure; Dynamic Skill Generation & Composition.
- **Decisão:** skills específicas, versionadas, com contrato lógico, ativação contextual, carregamento progressivo e adapters opcionais por ferramenta.
- **Justificação:** reutilização governada e contexto eficiente, preservando uma fonte de verdade.
- **Consequências:** distinguir Standard (norma), Skill (procedimento), Prompt (instrução concreta), Template (estrutura), Workflow (coordenação), Capability (operação necessária). Carregar metadados para discovery, procedimento na ativação e referências adicionais só quando necessárias. Estados Proposed/Approved/Deprecated/Superseded/Retired; criar skill apenas quando acrescentar procedimento operacional reutilizável. Não aprova skills específicas.

## DEC-03-005 — Adaptive Contract-Driven Prompting

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** instruções ambíguas ou distintas entre agentes podem alterar indevidamente âmbito, critérios e permissões.
- **Alternativas consideradas:** Strict Structured Prompt Contracts; Adaptive Contract-Driven Prompting; Contextual Freeform Prompting.
- **Decisão:** Task Contract canónico com objetivo, modo, âmbito, fontes, aceitação, autorização, verificação e resultados adequados ao risco; prompts derivados para cada papel e ferramenta.
- **Justificação:** compromisso estável com instruções adaptadas, sem criar um formulário ou ficheiro obrigatório.
- **Consequências:** contratos Simple/Standard/Extended conforme necessidade; modos PLAN_ONLY, IMPLEMENT, REVIEW e VALIDATE não ampliam autorização por si só. Context Package e handoff existentes são reutilizados. Prompts não podem reescrever aprovações; conteúdo externo não é autoridade. Mudanças materiais do contrato seguem DEC-01-004; outputs reportam evidências e limitações.

## DEC-03-006 — Adaptive Dependency-Aware Orchestration

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** tarefas compostas exigem coordenação de papéis, dependências, recursos e integração sem exigir motor de workflows.
- **Alternativas consideradas:** Strict Sequential Orchestration; Adaptive Dependency-Aware Orchestration; Fully Automated Multi-Agent Workflow Engine.
- **Decisão:** dividir tarefas em Work Units apenas quando útil e escolher execução sequencial, paralela ou condicional segundo dependências, contratos e riscos.
- **Justificação:** paralelismo quando seguro e resultados integrados com governação única.
- **Consequências:** cada Work Unit herda o âmbito do Task Contract principal, com owner, dependências, entradas, saídas e verificação. Evitar escritas concorrentes não coordenadas e conflitos em recursos partilhados. Orchestrator integra, especialistas validam; Work Units completas não significam Task Contract cumprido sem validação do conjunto. Bloqueios, falhas e reentrada são tratados proporcionalmente. Não impor branches/worktrees ou motores de orquestração.

## DEC-03-007 — Adaptive Evidence-Based Workflow Verification

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** a conformidade do resultado técnico não garante que os agentes tenham cumprido o Task Contract, os handoffs, as dependências e as autorizações durante a execução.
- **Alternativas consideradas:** Strict Workflow Compliance; Adaptive Evidence-Based Workflow Verification; Outcome-Only Workflow Validation.
- **Decisão:** adotar **verificação operacional baseada em evidências**, usando controlos `WF-*` selecionados por aplicabilidade e risco; integrar resultados nos `GATE-01` a `GATE-04` já existentes, sem criar um segundo sistema de governação.
- **Justificação:** rastreabilidade do processo e dos resultados, proporcional à tarefa e sem duplicar controlos `GOV-*` ou `ENG-*`.
- **Consequências:** checklist canónica `checklists/workflow.md` com `WF-001..012`; cada controlo aplicável identifica fonte, severidade, método, owner, evidência real e estado `Passed`, `Failed`, `Blocked/Not Run` ou `Not Applicable`. Verificações não executadas não são `Passed`; falhas bloqueantes impedem o gate correspondente, salvo exceção expressamente permitida e autorizada. Reutilizar evidência existente, documentar bloqueios e escalamentos materiais, minimizar logs sensíveis e evitar relatório autónomo por defeito.
- **Distinção de responsabilidades:** `GOV-*` verifica autoridade e governação; `ENG-*` avalia qualidade técnica; `WF-*` avalia a execução operacional e referencia evidências existentes. Revisões independentes exigem revisor realmente separado quando aplicável.
- **Princípio:** Verify the workflow. Preserve the contract. Trace the evidence. Govern without duplication.

## DEC-04-001 — Adaptive Risk-Based Validation Strategy

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** tarefas e tecnologias diferentes não justificam uma pirâmide universal de testes nem cobertura percentual arbitrária.
- **Alternativas consideradas:** Standardized Testing Pyramid; Adaptive Risk-Based Validation Strategy; End-to-End Driven Quality.
- **Decisão:** escolher os tipos, profundidade e ambientes de validação segundo requisitos, critérios de aceitação, risco, arquitetura e impacto.
- **Justificação:** testar o que importa sem exigir ferramentas ou suites desnecessárias.
- **Consequências:** definir âmbito, risco, verificações, dados de teste, evidências e limitações de forma proporcional. Unit, integration, contract, E2E, UI, accessibility e security aplicam-se apenas quando relevantes. Não impor percentagens de cobertura; não declarar executado o que não foi testado. Aplica `DEC-02-007`, não a substitui.
- **Princípio:** Test what matters. Match validation to risk. Automate where valuable. Prove what was verified.

## DEC-04-002 — Adaptive Risk-Based Code Review

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** testes automáticos e auto-revisões não identificam todos os problemas nem garantem independência.
- **Alternativas consideradas:** Mandatory Independent Code Review; Adaptive Risk-Based Code Review; Automation-First Code Review.
- **Decisão:** variar a profundidade de revisão pelo risco e impacto, distinguindo Self-Check, Automated Checks e revisão independente realizada por entidade separada quando exigida.
- **Justificação:** revisão eficaz e proporcional, sem burocracia nem independência fictícia.
- **Consequências:** analisar âmbito, requisitos, código, arquitetura, contratos, segurança, dados, testes, UI e regressões conforme aplicabilidade; findings Blocking/Conditional/Informational com evidência, resolução e revalidação das alterações afetadas. Não introduzir refactoring fora do âmbito. Alimentar GATE-03 existente.
- **Princípio:** Review what changed. Focus on risk. Be independent when required. Resolve findings with evidence.

## DEC-04-003 — Adaptive Capability-Based Quality Automation

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** verificações automáticas são úteis, mas ferramentas e controlos variam por stack, ambiente e risco.
- **Alternativas consideradas:** Standardized Quality Toolchain; Adaptive Capability-Based Quality Automation; Comprehensive Automation-First Quality Framework.
- **Decisão:** selecionar verificações e providers por capacidade, aplicabilidade e risco, com configuração identificável, execução autorizada e evidência efetiva.
- **Justificação:** automação portátil e relevante sem dependências nem pipelines universais.
- **Consequências:** categorias possíveis incluem formatting, lint, type/compile, build, testes, segurança, dependências, segredos, contratos e acessibilidade; usar `DEC-03-003` para seleção do provider. Em REVIEW/VALIDATE preferir verificações não mutáveis; auto-fix só no âmbito autorizado. Falhas e falsos positivos tratados sem enfraquecer silenciosamente standards. Resultados não provam mais do que o check executado.
- **Princípio:** Automate what matters. Use the right checks. Respect the environment. Trust evidence, not assumptions.

## DEC-04-004 — Adaptive Environment-Aware CI/CD

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** programas locais, projetos colaborativos e sistemas críticos exigem níveis distintos de execução e isolamento.
- **Alternativas consideradas:** Standardized CI/CD Pipeline; Adaptive Environment-Aware CI/CD; Centralized Continuous Delivery Platform.
- **Decisão:** escolher perfis Local-Only, CI-Enabled, Managed Delivery ou Controlled/Critical segundo necessidades e riscos; usar pipelines modulares e contratos de ambiente quando relevantes.
- **Justificação:** portabilidade sem pressupor CI/CD, cloud, containerização ou múltiplos ambientes.
- **Consequências:** identificar runtime, configurações, identidades, permissões, dados, triggers, artefactos e evidências aplicáveis. Isolar código não confiável de segredos privilegiados; distinguir CI de delivery/deployment; controlar integridade e reprodutibilidade proporcional. Sucesso da pipeline não autoriza merge/deployment.
- **Princípio:** Build reproducibly. Validate consistently. Isolate by risk. Automate only what adds value.

## DEC-04-005 — Adaptive Risk-Based Release Governance

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** artefactos verificados não estão necessariamente autorizados, executados ou confirmados no destino.
- **Alternativas consideradas:** Standardized Release Process; Adaptive Risk-Based Release Governance; Continuous Automated Release Management.
- **Decisão:** Release Contracts proporcionais, artefactos e revisões identificáveis, avaliação de prontidão, autorização aplicável, disponibilização e confirmação posterior.
- **Justificação:** permitir desde entrega local até deployment crítico, sem normalizar infraestrutura excessiva.
- **Consequências:** distinguir Prepared, Authorized, Executed e Verified; separar release, deployment e activation; versionamento adequado ao produto, sem SemVer/tag universal. GATE-04 valida autorização **antes** da operação aplicável; conclusão posterior verifica entrega, sem criar GATE-05. Merge, publicação e operações críticas requerem aprovação ou delegação válida.
- **Princípio:** Identify the release. Verify readiness. Authorize delivery. Confirm the outcome.

## DEC-04-006 — Adaptive Risk-Based Regression & Recovery

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** rollback de código pode não recuperar dados, migrações, transações externas nem compatibilidade.
- **Alternativas consideradas:** Standardized Rollback-First Recovery; Adaptive Risk-Based Regression & Recovery; Automated Resilience & Self-Healing.
- **Decisão:** prevenir regressões e selecionar contenção, rollback, forward fix, restauração ou compensação de acordo com impacto, reversibilidade, integridade e autorização.
- **Justificação:** recuperação segura e verificável sem pressupor reversão universal ou infraestrutura self-healing.
- **Consequências:** reutilizar a estratégia de regressão da 04.1; avaliar backups e a sua recuperabilidade quando relevantes, RTO/RPO apenas se justificados, efeitos irreversíveis e compatibilidade de dados. Não executar operações destrutivas sem salvaguardas e autoridade; confirmar estado recuperado e riscos residuais.
- **Princípio:** Prevent what matters. Detect what breaks. Recover safely. Verify the outcome.

## DEC-04-007 — Adaptive Evidence-Based Delivery Assurance

- **Data:** 2026-12-22
- **Estado:** Approved
- **Contexto:** a entrega precisa de visão consolidada de conformidade sem criar um quarto conjunto de controlos ou repetir testes.
- **Alternativas consideradas:** Formal Delivery Compliance Framework; Adaptive Evidence-Based Delivery Assurance; Automated Compliance & Delivery Certification.
- **Decisão:** consolidar resultados `GOV-*`, `ENG-*` e `WF-*` aplicáveis, com evidências reais ligadas a tarefa, versão, artefacto, revisões, exceções e autorizações; reutilizar `GATE-01..04`.
- **Justificação:** rastreabilidade e segurança da decisão de entrega, sem burocracia ou certificação fictícia.
- **Consequências:** Delivery Evidence Contract lógico e proporcional, sem ficheiro dedicado obrigatório; distinguir estado de execução, resultado de controlo e estado de entrega. Evidência deve ser autêntica, relevante, rastreável, atual e suficiente. `Failed` permanece `Failed` mesmo com exceção expressa admissível; `Blocked/Not Run` não é sucesso. GATE-04 precede operação autorizada; verificação posterior regista resultado real sem novo gate. Agregar no PR/handoff/report existente e evitar dados sensíveis.
- **Princípio:** Consolidate evidence. Verify applicability. Respect authorization. Deliver with confidence.

## Como adicionar ou rever decisões

Usar [decision-record.md](../templates/decision-record.md). Apenas o utilizador aprova decisões. Uma alteração posterior não apaga o histórico: criar nova decisão e marcar a anterior como **Superseded** com referência cruzada.

Este ficheiro regista apenas decisões efetivamente aprovadas; propostas ficam identificadas como tal noutros documentos ou em PRs até aprovação.
