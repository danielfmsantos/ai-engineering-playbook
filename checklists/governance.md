# Checklist — ENGINEERING-GOVERNANCE

**Fonte:** [Camada 01](../playbook/01-engineering-governance.md), `DEC-01-001` a `DEC-01-006`.  
**Aplicabilidade:** tarefas com agentes especializados ou alterações que exijam verificação de governação. Usar apenas controlos relevantes; não exigir relatório separado por tarefa trivial.

| ID | Controlo verificável | Evidência indicada | Aplicabilidade |
| --- | --- | --- | --- |
| GOV-001 | O papel e as responsabilidades de cada agente estão identificados | Atribuição da tarefa / contexto | Quando delegado |
| GOV-002 | Âmbito e autorização são explícitos | Pedido ou plano aprovado | Todas as alterações |
| GOV-003 | Decisões e instruções aplicáveis foram consultadas | Referências para fontes e versões | Quando relevantes |
| GOV-004 | Limites de autonomia e risco respeitados | Registo de decisões/escalamentos | Todas as alterações |
| GOV-005 | Diff corresponde ao âmbito e suporte indispensável | Diff + critérios de aceitação | Alterações ao código/docs |
| GOV-006 | Conflitos materiais foram resolvidos ou escalados | Decisão/impedimento documentado | Se houver conflito |
| GOV-007 | Contexto utilizado é verificável e atual | Commit, versão, referências | Handoff/continuidade |
| GOV-008 | Alterações significativas são rastreáveis | Req/task/PR/teste | Alterações significativas |
| GOV-009 | Verificações aplicáveis possuem resultados reais | Logs, testes, revisão ou reporte | Conclusão de execução |
| GOV-010 | Riscos, exceções e pendências foram comunicados | Governance Report/handoff/PR | Se aplicável |
| GOV-011 | Revisão independente não foi simulada | Identificação do revisor ou `Not Run` | Se revisão exigida |
| GOV-012 | Aprovação de entrega/merge/deployment existe | Aprovação/registro de delegação | Se aplicável |

## Estados e severidade

- **Resultado:** `Passed`, `Failed`, `Blocked/Not Run` ou `Not Applicable`.
- **Criticidade:** `Blocking` quando exigido por autorização, risco ou decisão aprovada; `Conditional` quando só se aplica em certos casos; `Informational` para observações.
- `Not Applicable` exige motivo quando houver dúvida. Um `Blocked/Not Run` nunca deve contar como `Passed`.
- Em controlos `Blocking`, não ultrapassar o gate até haver conformidade ou exceção admissível, expressa, com justificação, responsável e risco residual.
- Revisões e verificações automatizadas não substituem aprovação humana reservada.

## Verificações específicas por papel

| Papel | Foco adicional |
| --- | --- |
| Orchestrator | Contexto e versões, dependências, atribuição, gates, evidência consolidada |
| Analyst | Requisitos e critérios verificáveis; propostas distintas de aprovações |
| Architect | Alteração proporcional, compatibilidade e impactos arquiteturais |
| Developer | Implementação autorizada, sem refactoring oportunista, testes do âmbito |
| Code Reviewer | Revisão imparcial do diff, regressões e desvios ao âmbito |
| QA Engineer | Execução real de testes e rastreabilidade até aceitação |
| UX Reviewer | Conformidade com referências e standards UI/UX aprovados |

## Gates

- `GATE-01 Ready to Execute`: âmbito, autorização, papel e contexto necessários.
- `GATE-02 Implementation Complete`: implementação e verificações aplicáveis efetuadas.
- `GATE-03 Review Complete`: revisões exigidas efetivamente concluídas e bloqueios tratados.
- `GATE-04 Authorized Delivery`: evidências consolidadas e aprovação/delegação de entrega válida.

**Evitar duplicação:** reutilizar [DISCOVERY-COMPLETE](discovery-complete.md) e os controlos técnicos que vierem a ser definidos, sem cópias independentes.

## Governance Report — exemplo mínimo

```text
Task / branch / versão:
Âmbito autorizado:
Papéis participantes:
Verificações efetuadas + evidência:
Controlos Failed / Blocked / N/A (com motivo):
Riscos e pendências:
Revisão independente (se exigida):
Autorização de entrega (se exigida):
```

O relatório pode fazer parte da descrição da PR ou handoff, sem ficheiro dedicado.
