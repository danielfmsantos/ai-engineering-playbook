# Workflow Plan — [TASK-ID]

> **Template opcional para tarefas compostas**, autorizado por DEC-03-006. Pode ser uma tabela na issue, Task Contract ou PR. Não criar subtarefas artificiais nem ferramentas de orquestração obrigatórias.

## Parent Task & Constraints

- **Task Contract / version / approved scope:** [fonte]
- **Orchestrator / roles needed:**
- **Mode / risk / authorized operations:**
- **Relevant decisions / contracts / environment:**

## Work Units

| ID | Owner | Scope & expected output | Dependencies | Capabilities | Verification | Integration point |
| --- | --- | --- | --- | --- | --- | --- |
| WU-01 | ... | ... | None | ... | ... | ... |
| WU-02 | ... | ... | WU-01 | ... | ... | ... |

**Regra:** cada Work Unit herda o âmbito e os limites do contrato principal; ninguém cria autorização própria.

## Execution Strategy

- **Sequential dependencies:** [porquê]
- **Parallel candidates:** [porquê é seguro, recursos e contratos estáveis]
- **Conditional transitions:** [resultados / falhas / aprovações necessários]
- **Shared resources / conflict prevention:** [ficheiros, bases de dados, APIs, ambientes]
- **Handoffs / context reference:** [reutilizar template existente]

## Integration & Recovery

- **Integration owner:** Orchestrator para coordenação; papéis técnicos para validação.
- **Integration criteria:** critérios do Task Contract principal.
- **Failure handling:** corrigir unidade afetada; bloquear dependentes; revalidar resultados impactados.
- **Escalation:** alterações de âmbito, riscos novos e operações não autorizadas.

## Outcome (após execução, nunca presumir)

| Work Unit / integration | Result / status | Evidence | Pending |
| --- | --- | --- | --- |
| ... | Not Run | ... | ... |

- **Integrated result vs parent acceptance:**
- **Verification actually performed:**
- **Risks and approvals still needed:**

Ver [Camada 03](../playbook/03-agent-toolbox-workflows.md). **DEC-03-007 está pendente**; este template não aprova a checklist WF-* proposta nem acrescenta gates.
