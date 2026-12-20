# Registo de decisões — AI Engineering Playbook

**Estado:** 20 decisões `Approved`: Camada 00 (6), Camada 01 (6) e Camada 02 (8), aprovadas entre 2026-12-18 e 2026-12-20. Camadas 03–04 por discutir.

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

## Como adicionar ou rever decisões

Usar [decision-record.md](../templates/decision-record.md). Apenas o utilizador aprova decisões. Uma alteração posterior não apaga o histórico: criar nova decisão e marcar a anterior como **Superseded** com referência cruzada.

Este ficheiro regista apenas decisões efetivamente aprovadas; propostas ficam identificadas como tal noutros documentos ou em PRs até aprovação.
