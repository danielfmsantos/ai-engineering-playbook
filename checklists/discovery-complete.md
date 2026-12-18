# Checklist — DISCOVERY-COMPLETE

**Objetivo:** decidir se a descoberta pode terminar e o âmbito pode ser aprovado.  
**Aplicabilidade:** novos projetos e alterações significativas; adaptar a profundidade ao risco.  
**Regra:** `Not Run` não é `Passed`; não dispensar um critério obrigatório por conveniência.

| ID | Critério | Tipo | Evidência |
| --- | --- | --- | --- |
| CHK-DISC-001 | Problema e objetivo compreendidos | Obrigatório | Project brief |
| CHK-DISC-002 | Âmbito essencial e exclusões definidos | Obrigatório | Secção de scope |
| CHK-DISC-003 | Requisitos essenciais identificados | Obrigatório | Requisitos / brief |
| CHK-DISC-004 | Critérios de aceitação verificáveis | Obrigatório | Critérios com resultado observável |
| CHK-DISC-005 | Riscos críticos e restrições avaliados | Obrigatório | Registo de riscos e bloqueios |
| CHK-DISC-006 | Decisões aprovadas separadas de propostas e hipóteses | Obrigatório | Decision log |
| CHK-DISC-007 | Questões pendentes identificadas e classificadas | Obrigatório | Lista de open/deferred ou indicação explícita de nenhuma |
| CHK-DISC-008 | Complexidade avaliada de forma proporcional | Obrigatório | Justificação breve do nível indicativo e exceções |
| CHK-DISC-009 | Utilizadores e cenários essenciais considerados | Condicional | Cenários ou N/A justificado |
| CHK-DISC-010 | UI/UX, dados e integrações analisados | Condicional | Requisitos por domínio ou N/A |
| CHK-DISC-011 | Âmbito aprovado explicitamente pelo utilizador | Obrigatório para iniciar implementação significativa | Aprovação rastreável |

## Resultado do gate

- **Passed:** critérios obrigatórios cumpridos com evidência, sem bloqueios críticos ignorados e aprovação do âmbito quando exigida.
- **Failed:** há requisito obrigatório insatisfeito; regressar à descoberta.
- **Blocked/Not Run:** não existe evidência suficiente ou não foi possível verificar; não declarar aprovação.
- **Not Applicable:** permitido apenas em critérios condicionais com motivo explícito.

Questões não bloqueantes podem ficar **Deferred** com justificação. Exceções a controlos só são possíveis quando as regras aplicáveis o permitem, documentadas e aprovadas pelo responsável apropriado.

A aprovação do âmbito permite avançar para o planeamento/implementação **conforme o modo de trabalho autorizado**; não implica automaticamente aprovação de tecnologias, alterações arquiteturais ou deployment.
