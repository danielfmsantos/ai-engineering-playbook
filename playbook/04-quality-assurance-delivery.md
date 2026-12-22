# Camada 04 — Quality Assurance & Delivery

**Estado:** Approved — `DEC-04-001` a `DEC-04-007` (22/12/2026).  
**Âmbito:** operacionalizar validação, revisão, automação, CI/CD, releases, recuperação e garantia de entrega. A decisão sobre ferramentas, stacks e plataformas concretas continua dependente dos requisitos de cada projeto.  
**Fundação:** [descoberta](00-project-discovery.md), [governação](01-engineering-governance.md), [standards](02-engineering-design-standards.md), [workflows](03-agent-toolbox-workflows.md) e [decisões aprovadas](../decisions/DECISIONS.md).

> **Right-sized quality. Verifiable evidence. Authorized delivery. Safe recovery.**

## Interpretação e limites

- Esta camada define **como validar e entregar**, enquanto a Camada 02 estabelece princípios técnicos e a Camada 01 define autoridade, papéis, gates e autonomia.
- Aplicar apenas medidas, controlos, profundidade e ferramentas que os requisitos, o risco e a tecnologia justificarem. Um script local não necessita de CI/CD, cloud, staging ou um sistema de deployment.
- Reutilizar controlos [`GOV-*`](../checklists/governance.md), [`ENG-*`](../checklists/engineering.md) e [`WF-*`](../checklists/workflow.md). **Não criar `DEL-*`, `QA-*` nem `GATE-05`** para duplicar conformidade.
- Os quatro resultados de verificação são `Passed`, `Failed`, `Blocked/Not Run` e `Not Applicable`. Risco Low/Medium/High/Critical e severidade Blocking/Conditional/Informational são dimensões diferentes.
- Evidência de ferramenta ou revisão vale apenas para o critério e revisão efetivamente analisados. Sem prova, não declarar conformidade; não confundir testes automáticos, Self-Check e revisão independente.
- `PLAN_ONLY` não modifica artefactos; `IMPLEMENT`, `REVIEW` e `VALIDATE` respeitam as autorizações e efeitos permitidos pela Camada 03. Checks com auto-fix devem ser controlados.
- Um relatório, contrato ou template pode ser uma secção de mensagem, Task Contract, issue, PR ou release. **Não impor um ficheiro por tarefa, check, ambiente ou entrega.**

## 04.1 — Adaptive Risk-Based Validation Strategy (DEC-04-001)

> **Test what matters. Match validation to risk. Automate where valuable. Prove what was verified.**

Definir a estratégia de validação a partir de **requisitos e critérios de aceitação**, não de uma pirâmide de testes obrigatória. Analisar alcance das mudanças, comportamento existente, arquitetura, exposição e impacto de falha. Uma alteração de uma linha numa fronteira de autorização pode exigir maior rigor do que dezenas de alterações de texto.

### Contrato lógico de estratégia de testes

| Campo | Definição |
| --- | --- |
| `Scope` | Comportamentos e contratos que têm de ser demonstrados |
| `Risk & Impact` | Consequências de falha e superfícies afetadas |
| `Validation Types` | Unit, Component, Integration, Contract, E2E, Visual, Accessibility, Security, Performance ou outros **quando aplicáveis** |
| `Environment & Test Data` | Condições de execução e proteção de dados |
| `Automation` | Verificações reproduzíveis que acrescentam valor |
| `Expected Evidence` | Correspondência entre aceitação, check, versão e resultado |
| `Limitations` | Testes não executados, resultados bloqueados e justificação |

**Perfis orientadores:** Simple — validação focada na alteração; Standard — testes de componentes/integração/regressão relevantes; Advanced — contratos, fluxos e não funcionais aplicáveis; Critical — reforço de independência, salvaguardas e rastreabilidade. Perfis não são checklists fixas.

Reutilizar os princípios da [02.7](02-engineering-design-standards.md): testes relevantes, determinísticos, de comportamento, com asserções úteis. Não impor percentagem universal de cobertura ou E2E em projetos que não o justifiquem. Evidência de `Passed` não significa garantia absoluta de ausência de defeitos.

## 04.2 — Adaptive Risk-Based Code Review (DEC-04-002)

> **Review what changed. Focus on risk. Be independent when required. Resolve findings with evidence.**

O review deve analisar uma **revisão/diff identificável**, com base no âmbito, no Task Contract, nos standards aplicáveis e nas evidências. Escolher profundidade Lightweight, Standard ou Deep/Critical segundo risco — não segundo número de linhas ou ficheiros.

Distinguir:
- **Self-Check:** inspeção pelo autor, útil mas não independente.
- **Automated Checks:** verificações objetivas, não substituem análise de requisitos e arquitetura.
- **Independent Review:** avaliação por entidade realmente distinta quando exigida pelo risco/projeto. Uma segunda passagem do mesmo agente não é independente.

Aplicar conforme o alcance: âmbito, lógica, contratos, arquitetura, segurança, dados, UI/UX, acessibilidade, documentação, regressões e testes. Recorrer a especialistas já definidos na [Camada 01](01-engineering-governance.md) quando relevantes.

**Findings:** identificar localização, problema, impacto, severidade (Blocking / Conditional / Informational), evidência e correção ou disposição. Não exigir registo formal de sugestões triviais; findings bloqueantes exigem resolução ou exceção admissível e autorizada. O Reviewer não obtém autonomia para refactoring oportunista.

**Ciclo:** review → findings → correção autorizada → revalidação afetada → conclusão do review. Alterações materiais após a revisão podem invalidar parte da evidência. Reportar indisponibilidade de independência exigida como `Blocked/Not Run`. Alimentar `GATE-03 — Review Complete`, sem aprovação automática de merge/deploy.

## 04.3 — Adaptive Capability-Based Quality Automation (DEC-04-003)

> **Automate what matters. Use the right checks. Respect the environment. Trust evidence, not assumptions.**

Selecionar checks por capacidade, stack, risco, impacto e ferramentas **efetivamente disponíveis**. Categorias possíveis: formatting, lint, typecheck/compile, build, tests, static security, dependency checks, secret detection, contract/schema e accessibility. Nem todas se aplicam a todos os projetos.

### Quality Check Contract (lógico)

`Check ID`, `Purpose`, `Applicability`, `Provider`, `Version & Configuration`, `Inputs`, `Execution`, `Expected Result`, `Severity`, `Evidence`, `Failure Handling`, `Fallback`. Adaptar extensão à tarefa; `DEC-03-003` continua a determinar provider, permissões e fallback.

- Checks podem ser executados localmente, numa PR ou em CI, sem obrigatoriedade de pipeline.
- Em `REVIEW`/`VALIDATE`, preferir modo não mutável; comandos que reescrevem ficheiros, atualizam locks ou modificam estado exigem avaliação de efeitos e autorização.
- Não alterar ou desativar regras silenciosamente para produzir um resultado verde. Falsos positivos precisam de fundamentação, nunca de ocultação indiscriminada.
- Registar ferramenta/configuração, revisão, comando ou operação e resultado relevante, evitando logs excessivos ou sensíveis.
- Se o provider falhar ou não estiver disponível, distinguir falha do produto de falha de ambiente; declarar `Blocked/Not Run` quando não houver alternativa de prova equivalente.
- Quality checks devem ser suficientemente determinísticos, reprodutíveis, diagnósticos e proporcionais ao custo. Um build bem-sucedido não demonstra comportamento correto; análise automática de acessibilidade não prova conformidade total.

## 04.4 — Adaptive Environment-Aware CI/CD (DEC-04-004)

> **Build reproducibly. Validate consistently. Isolate by risk. Automate only what adds value.**

Escolher entre **Local-Only**, **CI-Enabled**, **Managed Delivery** e **Controlled/Critical Delivery** conforme necessidades, colaboração, exposição e riscos, sem relação rígida com tamanho do projeto. CI (integração) é distinta de continuous delivery e continuous deployment. Nenhuma obriga à adoção das outras.

### Execution Environment Contract (lógico)

`Environment ID`, `Purpose`, `Execution Location`, `Runtime & Versions`, `Configuration`, `Identity & Permissions`, `Data Classification`, `Allowed Operations`, `Required Checks`, `Artifacts`, `Evidence`, `Recovery`.

- Triggers possíveis: local, push, PR, merge, manual, scheduled, release/tag — **apenas quando justificados e autorizados**. Triggers não conferem novas permissões.
- Compor pipelines a partir dos checks 04.1/04.3: source/versions, dependências, análises, testes, build, artefactos e evidências conforme aplicabilidade; não há pipeline universal.
- Isolamento depende de permissões e recursos **reais**, não apenas de nomes Development/QA/Production. Ambientes podem partilhar infraestrutura, mas riscos cruzados e acessos têm de ser explícitos.
- Código não confiável não recebe automaticamente segredos, privilégios ou escrita em sistemas sensíveis. Praticar menor privilégio, controlo de credenciais e dados de teste.
- Associar artefactos às revisões, configurações e verificações relevantes; preservar integridade e reprodutibilidade proporcionais. Containers, runners específicos, cloud e plataformas CI são opções, não obrigações.
- Falha de pipeline exige diagnóstico; cancelamento ou falha infraestrutural não é `Passed`. Resultado verde **não autoriza por si só** merge, release ou deployment.

## 04.5 — Adaptive Risk-Based Release Governance (DEC-04-005)

> **Identify the release. Verify readiness. Authorize delivery. Confirm the outcome.**

Distinguir **Build** (gerar artefacto), **Release Candidate** (candidato), **Release** (versão disponibilizada), **Deployment** (instalação/ativação técnica), **Activation** (disponibilidade efetiva) e **Delivery Verification** (confirmação no destino). Uma entrega pode ser um ZIP local ou um deployment em produção: ambos precisam de identificação e autorização aplicável, sem processo universal de release.

### Release Contract (lógico)

`Release ID`, `Version / Source Revision`, `Artifact & Integrity`, `Destination`, `Approved Scope`, `Dependencies`, `Verification Evidence`, `Known Limitations`, `Authorization`, `Execution Method`, `Post-Delivery Checks`, `Recovery Reference`.

**Perfis orientadores:** Local/Artifact, Standard Application, Managed Environment, Critical/Controlled. Não impor SemVer, tags em todas as alterações, blue-green, canary, feature flags ou infraestrutura de rollout.

**Readiness:** comparar artefacto/revisão com âmbito, critérios de aceitação, findings, compatibilidade, dependências, riscos e autorizações. Sempre que relevante, promover **o mesmo artefacto verificado** e não reconstruir silenciosamente outro entre validação e entrega. Rebuilds materiais exigem reavaliação da evidência.

**Quatro estados conceptuais distintos:**

| Estado | Significado |
| --- | --- |
| `Prepared` | Conteúdo e evidências preparados, ainda sem necessariamente existir autorização |
| `Authorized` | Operação de entrega permitida por autoridade ou delegação válida |
| `Executed` | Operação efetivamente realizada, sem presumir sucesso final |
| `Verified` | Resultado no destino confirmado com evidência |

**`GATE-04 — Authorized Delivery` precede a operação que requer autorização.** A confirmação posterior `Verified` não é pré-condição impossível do mesmo gate nem cria `GATE-05`. A execução posterior pode falhar e deve ser reportada como tal.

Uma autorização para implementar não concede automaticamente autorização para merge, publicação, deploy ou operações de produção. Delegação antecipada expressa é válida dentro dos limites aprovados. Estratégias de deployment e comunicação devem acompanhar risco e consumidores. Falhas de entrega acionam análise/recuperação da 04.6.

## 04.6 — Adaptive Risk-Based Regression & Recovery (DEC-04-006)

> **Prevent what matters. Detect what breaks. Recover safely. Verify the outcome.**

Prevenir e detetar regressões por testes e verificação de compatibilidade da 04.1; não criar outra pirâmide de testes. Identificar comportamento preservado, superfícies afetadas, mudanças de contratos e efeitos externos.

A resposta a falhas segue o fluxo conceptual **detetar → avaliar impacto → conter quando necessário → selecionar estratégia autorizada → executar → verificar recuperação e riscos residuais**. Não assumir rollback como primeira ou única resposta.

| Estratégia | Quando pode servir | Limitação |
| --- | --- | --- |
| `Rollback` | Versão anterior conhecida, disponível e compatível | Pode não reverter dados nem efeitos externos |
| `Forward Fix` | Correção localizada e verificável | É uma nova mudança com novo risco |
| `Restore` | Dados/estado recuperáveis de salvaguardas válidas | Pode perder alterações posteriores; requer análise |
| `Mitigation / Feature Disable` | Conter funcionalidade ou exposição | Mecanismo pode não existir; disponibilidade afetada |
| `Compensating Action` | Efeitos externos já aplicados e compensáveis | Não equivale necessariamente a reversão completa |
| `Manual Recovery` | Intervenção específica e controlada | Requer autorização e procedimentos adequados |

### Recovery Contract (lógico)

`Recovery Reference`, `Affected Scope`, `Failure Condition`, `Impact & Risk`, `Recovery Objective`, `Available Strategies`, `Prerequisites`, `Authorization`, `Execution Method`, `Verification`, `Residual Risk`.

**Dados:** rollback do código não recupera automaticamente esquemas, transformações, transações externas ou integrações. Antes de operações que possam perder dados, avaliar cópia/backup, compatibilidade, capacidade real de restauração e efeitos posteriores. Backup existente não prova restauro possível. Não restaurar indiscriminadamente produção nem executar scripts destrutivos sem autoridade.

Objetivos **RTO** (tempo de recuperação pretendido) e **RPO** (perda máxima tolerada em tempo) quando forem relevantes, definidos por requisitos e autoridade, sem valores inventados. Projetos descartáveis podem não necessitar de planos extensos; sistemas críticos podem necessitar de ensaios e salvaguardas verificáveis.

A urgência não amplia a autonomia dos agentes. A recuperação pode ser automática apenas se existir política/delegação aprovada, com limites e condições concretas. Um comando de rollback concluído não prova que o sistema ou os dados recuperaram. Confirmar o estado final e comunicar limitações.

## 04.7 — Adaptive Evidence-Based Delivery Assurance (DEC-04-007)

> **Consolidate evidence. Verify applicability. Respect authorization. Deliver with confidence.**

Consolidar resultados **existentes**, evitando criar controlos `DEL-*` ou `QA-*` paralelos:

| Fonte | Responsabilidade | Como contribui |
| --- | --- | --- |
| [`GOV-*`](../checklists/governance.md) | Autoridade, âmbito, decisões, independência e gates | Aprovações, direitos, pareceres e limites reais |
| [`ENG-*`](../checklists/engineering.md) | Qualidade técnica, standards, testes e segurança | Verificações e evidências técnicas efetivas |
| [`WF-*`](../checklists/workflow.md) | Execução operacional, capacidades, handoffs e integração | Prova de que o processo respeitou o contrato |

O **Delivery Evidence Contract** é um resumo *lógico*, proporcional, que referencia o já existente: `Delivery Reference`, `Approved Scope`, `Source Revision`, `Artifact Identity`, `Applicable Controls`, `Validation Evidence`, `Review Evidence`, `Known Limitations`, `Exceptions`, `Residual Risk`, `Authorization`, `Delivery Outcome` e `Verification Outcome` quando existirem.

**Qualidade da evidência:** authenticity (executada), relevance (critério certo), traceability (tarefa/revisão/artefacto), freshness (ainda válida após modificações) e completeness (critérios obrigatórios aplicáveis). Testes na revisão A não provam automaticamente a revisão B. Reavaliar e reexecutar o necessário se alterações materiais invalidarem evidências anteriores.

**Resultados e exceções:** `Passed`, `Failed`, `Blocked/Not Run`, `Not Applicable` são os estados canónicos dos controlos; `Implemented`/`Verifying`/`Reviewing` descrevem progresso, e `Prepared`/`Authorized`/`Executed`/`Verified` descrevem entrega. Um resultado `Failed` permanece falhado mesmo quando exceção expressamente permitida e autorizada possibilita avanço; a exceção fica registada juntamente com o risco residual. Não promover `Not Run` a `Passed`.

**Consolidação:** especialistas verificam o seu domínio, Orchestrator integra resultados e apresenta lacunas; aprovação humana/delegada continua com a autoridade competente. O relatório pode ser apenas uma tabela ou nota em PR, issue, release ou handoff; não impor dashboard, assinatura criptográfica ou base de dados de auditoria.

### Relação com os gates existentes

| Gate | Papel |
| --- | --- |
| `GATE-01 — Ready to Execute` | Âmbito, riscos, estratégia de validação, papéis e autorização suficientes |
| `GATE-02 — Implementation Complete` | Alterações e verificações pertinentes efetivamente concluídas |
| `GATE-03 — Review Complete` | Revisões exigidas e findings bloqueantes tratados |
| `GATE-04 — Authorized Delivery` | Readiness, evidências, riscos e autorização aplicáveis **antes da entrega** |

**Depois de GATE-04:** executar apenas a operação autorizada, registar destino/versão/resultado e realizar confirmação posterior quando pertinente. A confirmação pós-entrega atualiza o registo, **sem um quinto gate**. Se falhar, aplicar 04.6 e não alegar `Verified`.

## Coerência transversal entre as Camadas 00–04

1. **Checkpoints de descoberta vs gates:** a Camada 00 descreve PROJECT-START e DISCOVERY-COMPLETE; a Camada 01 estabelece GATE-01..04. Reutilizar evidências e não exigir aprovações redundantes quando objetivos coincidirem.
2. **Standards vs testes:** a Camada 02 estabelece critérios de qualidade; a 04.1 seleciona provas e a 04.3 operacionaliza checks. Não criar standards técnicos novos por omissão da stack.
3. **Revisão independente:** papéis lógicos sequenciais não equivalem a entidade independente; se a independência obrigatória estiver indisponível, reportar `Blocked/Not Run`.
4. **Task Contract vs contratos de execução/entrega:** Task Contract governa objetivo/âmbito/permissões; Quality Check, Environment, Release, Recovery e Delivery Evidence Contracts descrevem aspetos específicos **sem novas autoridades nem ficheiros obrigatórios**.
5. **Autorização vs sucesso técnico:** CI verde, review concluída ou release candidate pronto não autorizam automaticamente merge/deployment; GATE-04 precede operações que dependem de aprovação.
6. **Rollback vs dados:** reverter código não reverte automaticamente dados, migrações ou operações externas; salvaguardas e compatibilidade conforme risco.
7. **Exceções e estados:** conservar `Failed` e `Blocked/Not Run` como resultados reais; exceções autorizadas são informações separadas e não alteram a evidência.
8. **Uma evidência, vários controlos:** reutilizar resultados para GOV/ENG/WF quando o mesmo artefacto demonstrar cada critério; não voltar a executar testes só para produzir relatórios diferentes.
9. **Modo autorizado:** PLAN_ONLY limita-se a planeamento, e checks ou auto-fix que alterem artefactos exigem âmbito e permissões explícitas. Disponibilidade da ferramenta não concede autorização.
10. **Right-Sized Engineering:** todos os contratos e perfis são lógicos e adaptativos. Projetos pequenos não necessitam de infraestrutura, relatórios ou controlos que não lhes sejam aplicáveis.

## Exemplo de resumo proporcional (ilustrativo, não executado)

```text
Task / approved scope / revision / artifact:
Applicable GOV, ENG, WF checks + evidence references:
Validation: Passed | Failed | Blocked/Not Run | Not Applicable
Review: type, real reviewer, findings and status:
Known limitations / exceptions / residual risk:
Readiness status:
GATE-04 authority / approval / permitted action:
Delivery executed? Result, destination and revision:
Post-delivery verification performed? Actual outcome:
```

Uma alteração documental simples pode ser comunicada com poucas linhas; um sistema crítico requer maior detalhe e autorizações, sem duplicar controlos.

## Próximas fases (não concluídas pela aprovação desta camada)

- **Auditoria transversal às cinco camadas:** verificar hierarquia, onboarding de agentes, sobreposições, mecanismos não implementados e legibilidade do processo.
- **Validação num projeto pequeno:** conduzir um caso real de ponta a ponta e registar melhorias suportadas por observações, sem alterações especulativas.

A publicação documental desta camada não equivale a testes de software, auditoria transversal executada, adoção de CI/CD ou validação prática já concluída.

## Referências

- [Decisões aprovadas](../decisions/DECISIONS.md)
- [Project Discovery](00-project-discovery.md)
- [Engineering Governance](01-engineering-governance.md)
- [Engineering & Design Standards](02-engineering-design-standards.md)
- [Agent Toolbox & Workflows](03-agent-toolbox-workflows.md)
- [Governance Checklist](../checklists/governance.md)
- [Engineering Checklist](../checklists/engineering.md)
- [Workflow Checklist](../checklists/workflow.md)
- [Task Contract Template](../templates/task-contract.md)
- [Agent Handoff Template](../templates/agent-handoff.md)
- [Workflow Plan Template](../templates/workflow-plan.md)
