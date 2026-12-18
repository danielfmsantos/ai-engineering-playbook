# Registo de decisões — AI Engineering Playbook

**Estado:** seis decisões `Approved` para a Camada 00, em **2026-12-18**. Outras camadas ainda não foram aprovadas.

## Índice

| ID | Tema | Decisão | Estado |
| --- | --- | --- | --- |
| DEC-00-001 | Entrevista | Híbrida e adaptativa | Approved |
| DEC-00-002 | Descoberta | Proporcional ao risco e complexidade | Approved |
| DEC-00-003 | Toolbox | Contextual e adaptativa | Approved |
| DEC-00-004 | Engenharia | Avaliação híbrida de complexidade | Approved |
| DEC-00-005 | Documentação | Adaptativa com núcleo obrigatório | Approved |
| DEC-00-006 | Quality gates | Checklists híbridas e proporcionais | Approved |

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

## Como adicionar ou rever decisões

Usar [decision-record.md](../templates/decision-record.md). Apenas o utilizador aprova decisões. Uma alteração posterior não apaga o histórico: criar nova decisão e marcar a anterior como **Superseded** com referência cruzada.

Este ficheiro regista apenas decisões efetivamente aprovadas; propostas ficam identificadas como tal noutros documentos ou em PRs até aprovação.
