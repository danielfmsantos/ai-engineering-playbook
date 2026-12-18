# AI Engineering Playbook

> **Start simple. Stay consistent. Evolve deliberately.**

Playbook pessoal e público para orientar o desenvolvimento de software assistido por agentes de IA. Reúne decisões, processos, standards, toolboxes, templates e verificações para produzir soluções adequadas ao problema, com código sustentável e consistência de UI/UX.

**Estado:** Camada 00 aprovada (6 decisões). Camadas seguintes em planeamento.  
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
| 01 — Engineering Governance | Papéis, autonomia, instruções e gestão de mudanças | Por discutir |
| 02 — Engineering & Design Standards | Código, arquitetura, segurança, dados e UI/UX | Por discutir |
| 03 — Agent Toolbox & Workflows | Skills, prompts e processos de execução | Por discutir |
| 04 — Quality Assurance & Delivery | Verificações técnicas, revisões e entrega | Por discutir |

Ver [ROADMAP.md](ROADMAP.md) e a [especificação da Camada 00](playbook/00-project-discovery.md).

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
│   └── 00-project-discovery.md
├── decisions/
│   └── DECISIONS.md
├── toolboxes/
│   └── README.md
├── checklists/
│   ├── project-start.md
│   └── discovery-complete.md
└── templates/
    ├── project-brief.md
    ├── requirements.md
    └── decision-record.md
```

## Princípios

**Requirements before technology · Ask only what matters · Recommend, don't impose · Right-sized engineering · Quality without bureaucracy · Document what matters · Verify, don't assume.**

O repositório é público. Não incluir credenciais, dados de clientes nem detalhes internos de projetos privados. Publicar apenas informação própria e exemplos genéricos.

## Licença

[MIT](LICENSE) — Copyright (c) 2026 Daniel Santos.
