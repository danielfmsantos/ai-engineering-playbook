# Checklist — Workflow Verification & Operational Compliance

**Fonte:** [Camada 03.7](../playbook/03-agent-toolbox-workflows.md), `DEC-03-007` — Adaptive Evidence-Based Workflow Verification.  
**Modelo:** checklists proporcionais; selecionar apenas controlos operacionais aplicáveis à tarefa e ao risco.  
**Integração:** complementa [governance.md](governance.md) (`GOV-*`) e [engineering.md](engineering.md) (`ENG-*`) e alimenta **somente** os `GATE-01` a `GATE-04` existentes.  
**Importante:** não é necessário criar relatório separado por tarefa, executar todas as verificações ou introduzir ferramentas de auditoria.

## Contrato de controlo

Cada verificação selecionada indica `ID`, `Source`, `Applicability`, `Severity`, `Validation`, `Evidence`, `Owner` e `Result`.

- **Resultados:** `Passed`, `Failed`, `Blocked/Not Run`, `Not Applicable`.
- **Severidade:** `Blocking` (condição obrigatória aplicável), `Conditional` (só quando a situação existir, podendo tornar-se bloqueante), `Informational` (observação). Não confundir com risco Low/Medium/High/Critical.
- **Aplicabilidade:** um controlo sem objeto relevante é `Not Applicable`, não requer implementação do objeto para poder ser executado.
- **Evidência:** resultado real, ligado à tarefa/versão/artefacto. Não tratar uma declaração sem suporte como `Passed`.
- **Owner:** papel responsável por recolher/verificar o indício; o Orchestrator pode consolidar, mas não se atribui revisão independente fictícia.
- **Exceções:** `Failed` ou `Blocked/Not Run` de verificação bloqueante impedem gate aplicável, salvo exceção expressamente admissível e autorizada, com justificação e risco residual.

## Controlos WF-*

| ID | Source | Applicability / critério de verificação | Severity base | Owner | Validation / Evidence |
| --- | --- | --- | --- | --- | --- |
| `WF-001` | DEC-03-005; DEC-01-004 | Sempre que existe execução/alteração: objetivo, scope, exclusões e critérios do Task Contract preservados; alterações materiais aprovadas | Blocking quando aplicável | Orchestrator / responsável | Comparar contrato e operações/artefactos finais; alterações de âmbito e respetivas aprovações |
| `WF-002` | DEC-03-001; DEC-01-001 | Quando papéis são delegados: ações efetivas atribuídas aos papéis certos, sem alegar independência não demonstrada | Conditional | Orchestrator | Atribuições, executor real, handoff/review realizada; para independência referir GOV existente |
| `WF-003` | DEC-03-003; DEC-01-002 | Quando ferramentas/capacidades são usadas: operações suportadas pelo provider real e pela autorização aplicável | Blocking quando aplicável | Agente executor / Orchestrator | Operações efetivas, permissões aprovadas, resultados/falhas; referenciar GOV sem repetir política |
| `WF-004` | DEC-03-004 | Quando skills são ativadas: triggers, versão e contexto adequados, sem novas autorizações | Conditional | Agente executor | Skill efetivamente aplicada, referência da versão, correspondência com tarefa |
| `WF-005` | DEC-03-006 | Quando há Work Units com dependências: pré-requisitos satisfeitos antes da execução dependente | Conditional | Orchestrator | Plano de Work Units, contratos/resultados de antecessores, ordem efetiva |
| `WF-006` | DEC-03-006 | Quando há concorrência: recursos partilhados e contratos coordenados, sem escrita incompatível nem efeitos duplicados | Conditional | Orchestrator / Developer | Isolamento, estratégia de integração, conflitos resolvidos, resultados de execução |
| `WF-007` | DEC-03-002; DEC-01-005 | Quando ocorre transferência relevante de responsabilidade/sessão: contexto, versões, progresso e próximo passo autorizado transmitidos | Conditional | Agente que entrega / recebe | Agent Context e Handoff, commit/versão, confirmação de contexto relevante |
| `WF-008` | DEC-03-006 | Quando existem Work Units: outputs individuais produzidos e verificados segundo critérios pertinentes | Conditional | Owner da Work Unit / Orchestrator | Outputs e evidências por Work Unit, falhas e pendências |
| `WF-009` | DEC-03-006; DEC-03-005 | Quando há trabalho composto/integrado: artefactos combinados satisfazem aceitação da tarefa principal | Blocking quando aplicável | QA Engineer / Orchestrator | Verificações de integração efetivamente executadas, resultados e referência ao contrato |
| `WF-010` | DEC-03-007; DEC-02-008 | Sempre que se comunicam resultados de verificação: alegações suportadas por evidências proporcionais e identificáveis | Blocking quando aplicável | Orchestrator / verificador | Referências para testes, relatórios, diff, comandos, outputs e revisões reais; reutilizar ENG/GOV |
| `WF-011` | DEC-03-002; DEC-03-006; DEC-01-004 | Quando surgem falhas, bloqueios, conflitos ou desvios: tratamento, reentrada e escalamentos adequados | Conditional | Orchestrator / responsável | Histórico de bloqueios, decisões, correções, revalidação e aprovação quando necessária |
| `WF-012` | DEC-03-002; DEC-01-006 | Quando ocorrem transições e entrega: estados consistentes e condições dos `GATE-01..04` aplicáveis respeitadas | Blocking quando aplicável | Orchestrator | Estado de tarefa, resultado do gate, pendências e autorização efetiva |

**Nota:** a severidade base indica a expectativa para o controlo aplicável; ajustar ao risco e às obrigações do projeto sem permitir que uma reclassificação contorne requisitos bloqueantes. A independência de revisão é governada pela Camada 01, não pela atribuição fictícia de papéis.

## Limites de sobreposição

| Conformidade existente | O que WF acrescenta (sem duplicar) |
| --- | --- |
| `GOV-002/004` âmbito e autonomia | `WF-001/003` compara as operações *realizadas* com âmbito e autorizações já estabelecidos |
| `GOV-001/007` papéis e contexto | `WF-002/007` verifica atribuições e transferências concretas |
| `ENG-*` qualidade e testes | `WF-008/009/010` confirma outputs, integração e rastreabilidade das evidências existentes |
| `GATE-01..04` progressão | `WF-012` verifica os estados e as transições, sem criar gate novo |

**Regra:** uma evidência pode sustentar vários controlos quando provar efetivamente cada critério. Não reexecutar testes para preencher outra checklist, salvo necessidade real de revalidação.

## Aplicação nos gates existentes

| Gate | Controlos WF a avaliar quando relevantes |
| --- | --- |
| `GATE-01` — Ready to Execute | Critérios e riscos de contrato, papéis, capacidades, dependências e plano de verificação definidos |
| `GATE-02` — Implementation Complete | Execução de Work Units e verificações aplicáveis realmente efetuadas |
| `GATE-03` — Review Complete | Integração e revisões exigidas concluídas; bloqueios e handoffs pertinentes tratados |
| `GATE-04` — Authorized Delivery | Evidências e autorizações consolidadas; estado de entrega não presumido |

## Relatório operacional mínimo (pode integrar PR / governance report / handoff)

```text
Task / approved contract / revision:
Risk and execution mode:
WF controls activated (reason when not obvious):
For each: ID | Severity | Result | Evidence reference | Owner
Failed / Blocked / Not Applicable + reason:
Dependencies / handoffs / integration pending:
Authorized escalations / residual risk:
Existing GATE status, actual approval and next authorized action:
```

Não copiar resultados exemplificativos como factos; não reproduzir segredos ou logs sensíveis. Para uma alteração trivial, uma frase sobre âmbito, autorização e verificação pode ser suficiente.

## Fronteiras com a Camada 04

Os controlos acima verificam a **execução operacional**; não estabelecem CI/CD, suites de testes, release pipelines, cobertura obrigatória, infraestrutura de telemetria ou políticas de deploy. Esses temas continuam para aprovação futura na Camada 04.

