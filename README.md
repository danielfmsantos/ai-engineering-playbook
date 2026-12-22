# AI Engineering Playbook

> **Start simple. Stay consistent. Evolve deliberately.**

Playbook pessoal e público para orientar o desenvolvimento de software assistido por agentes de IA. Reúne decisões, processos, standards, toolboxes, templates e verificações para produzir soluções adequadas ao problema, com código sustentável e consistência de UI/UX.

**Estado:** Camadas 00–04 aprovadas (**34 decisões Approved**). Auditoria transversal e validação num projeto-piloto ainda por realizar.  
**Idioma de referência:** português de Portugal (pt-PT); nomes técnicos e identificadores podem estar em inglês.

## Objetivo

Um agente deve:
- compreender **o que** é necessário antes de propor **como** implementar;
- orientar decisões sem as tomar pelo utilizador;
- privilegiar a solução mais simples que satisfaça os requisitos e o risco;
- preservar as decisões aprovadas e o âmbito autorizado;
- verificar o trabalho com evidências, nunca apenas com afirmações.

Este repositório documenta **como trabalhar**. Cada projeto mantém a sua própria visão, requisitos, decisões, especificações e testes. Não é uma biblioteca de código, framework ou stack obrigatória.

## Estado das camadas

| Camada | Âmbito | Estado |
| --- | --- | --- |
| 00 — Project Discovery & Interview | Entrevista, toolbox, complexidade, documentação e gates | **Aprovada** |
| 01 — Engineering Governance | Papéis especializados, autonomia, hierarquia, mudanças, contexto e gates | **Aprovada** |
| 02 — Engineering & Design Standards | Engenharia, arquitetura, perfis, dados, segurança, UI/UX e qualidade | **Aprovada** |
| 03 — Agent Toolbox & Workflows | Execução híbrida, lifecycle, capacidades, skills, contratos e orquestração | **Aprovada — 7/7** |
| 04 — Quality Assurance & Delivery | Testes, revisão, automação, CI/CD, releases, recuperação e garantia de entrega | **Aprovada — 7/7** |

Ver [ROADMAP.md](ROADMAP.md), [Camada 00](playbook/00-project-discovery.md), [Camada 01](playbook/01-engineering-governance.md), [Camada 02](playbook/02-engineering-design-standards.md) , [Camada 03](playbook/03-agent-toolbox-workflows.md) e [Camada 04](playbook/04-quality-assurance-delivery.md).

## Começar um projeto com este Playbook

1. Identificar se o pedido é um projeto novo, alteração, bug, refactoring, UI/UX ou tarefa simples.
2. Conduzir descoberta **híbrida e proporcional**; consultar contexto já aprovado.
3. Ativar apenas as áreas relevantes da [Toolbox](toolboxes/README.md).
4. Definir âmbito, requisitos, critérios de aceitação e decisões usando o [project brief](templates/project-brief.md).
5. Aplicar [PROJECT-START](checklists/project-start.md) e [DISCOVERY-COMPLETE](checklists/discovery-complete.md) com evidências, antes de avançar quando o gate for aplicável.

Tarefas simples e claras **não** precisam de entrevista completa nem de documentos em excesso.

## Fonte de verdade e estados

- **Approved:** decisão aprovada explicitamente pelo utilizador.
- **Proposed:** recomendação ainda por validar.
- **Open:** questão por resolver.
- **Deferred:** decisão adiada conscientemente.
- **Rejected / Superseded:** proposta rejeitada / decisão substituída por nova decisão documentada.
- **Assumption:** hipótese identificada; não equivale a aprovação.

Decisões aprovadas: [DECISIONS.md](decisions/DECISIONS.md). Uma decisão só muda por nova decisão explícita com referência à anterior. A memória de uma conversa não substitui documentação versionada.

## Estrutura

```text
.
├── AGENTS.md
├── README.md
├── ROADMAP.md
├── LICENSE
├── playbook/
│   ├── 00-project-discovery.md
│   ├── 01-engineering-governance.md
│   ├── 02-engineering-design-standards.md
│   ├── 03-agent-toolbox-workflows.md
│   └── 04-quality-assurance-delivery.md
├── decisions/
│   └── DECISIONS.md
├── standards/
│   └── README.md
├── toolboxes/
│   └── README.md
├── checklists/
│   ├── project-start.md
│   ├── discovery-complete.md
│   ├── governance.md
│   ├── engineering.md
│   └── workflow.md
└── templates/
    ├── project-brief.md
    ├── requirements.md
    ├── decision-record.md
    ├── agent-context.md
    ├── agent-handoff.md
    ├── technology-profile.md
    ├── task-contract.md
    ├── skill-definition.md
    └── workflow-plan.md
```

## Governação dos agentes

A [Camada 01](playbook/01-engineering-governance.md) define agentes especializados, autonomia proporcional ao risco, fontes canónicas, controlo de alterações e handoffs rastreáveis. Usar a [checklist de governação](checklists/governance.md) apenas nos controlos aplicáveis. Os [templates de contexto](templates/agent-context.md) e [handoff](templates/agent-handoff.md) não exigem um ficheiro novo por tarefa.

## Standards de engenharia

A [Camada 02](playbook/02-engineering-design-standards.md) define os princípios comuns de desenvolvimento, a seleção de arquitetura, perfis tecnológicos, contratos, segurança, design e qualidade. Consultar o [catálogo de standards](standards/README.md) e aplicar apenas os controlos relevantes da [checklist de engenharia](checklists/engineering.md). O [template de perfil tecnológico](templates/technology-profile.md) não implica aprovação de uma stack ou versão concreta.

## Execução de agentes e workflows

A [Camada 03](playbook/03-agent-toolbox-workflows.md) descreve o modelo híbrido de papéis, lifecycle, ativação operacional de capacidades, skills modulares, Task Contracts e coordenação por dependências. Consultar a [Toolbox](toolboxes/README.md) para distinguir **apoio à decisão** de **capacidades de execução**. Os [templates Task Contract](templates/task-contract.md), [Skill Definition](templates/skill-definition.md) e [Workflow Plan](templates/workflow-plan.md) são opcionais e adaptativos. A [checklist de workflow](checklists/workflow.md) aplica os controlos `WF-*` selecionados por relevância, reutilizando evidências de `GOV-*` e `ENG-*` e os mesmos quatro gates.

## Quality Assurance & Delivery

A [Camada 04](playbook/04-quality-assurance-delivery.md) operacionaliza a estratégia de testes, a revisão proporcional ao risco, as verificações automáticas, os ambientes/CI/CD, as releases, a recuperação e a consolidação de evidências. Reutiliza as [checklists GOV](checklists/governance.md), [ENG](checklists/engineering.md) e [WF](checklists/workflow.md) e os **quatro gates existentes**, sem criar uma quarta checklist de compliance. CI/CD, cloud, ferramentas, ambientes múltiplos e formatos de relatório **não são obrigações universais**. A auditoria transversal às cinco camadas e a validação prática estão planeadas, não concluídas.

## Princípios

**Requirements before technology · Ask only what matters · Recommend, don't impose · Right-sized engineering · Quality without bureaucracy · Document what matters · Verify, don't assume.**

O repositório é público. Não incluir credenciais, dados de clientes nem detalhes internos de projetos privados. Publicar apenas informação própria e exemplos genéricos.

## Licença

[MIT](LICENSE) — Copyright (c) 2026 Daniel Santos.
