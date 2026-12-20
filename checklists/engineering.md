# Engineering Standards — Modular Compliance Checklist

**Fonte:** [Camada 02](../playbook/02-engineering-design-standards.md) e `DEC-02-001..008`.  
**Integração:** complementa [governance.md](governance.md) e os `GATE-01..04` existentes. Não cria approval gates adicionais.  
**Âmbito:** selecionar verificações de engenharia aplicáveis; não aplicar indiscriminadamente todas.

## Contrato de controlo

Cada controlo deve reportar:
- `ID` único, `Source` da regra, `Applicability` objetiva;
- `Severity`: `Blocking` quando exigido, `Conditional` quando depende do contexto, `Informational` para observação;
- `Validation` (método), `Evidence` (resultado verificável), `Owner` (papel responsável);
- `Result`: `Passed`, `Failed`, `Blocked/Not Run` ou `Not Applicable`, com explicação quando pertinente.

**Risco da tarefa** (Low/Medium/High/Critical) e **severidade do controlo** são dimensões diferentes. Um controlo condicional pode tornar-se bloqueante quando aplicável. Falta de evidência não é aprovação.

## Controlos universais e arquiteturais

| ID | Source | Applicability / critério de aprovação | Owner | Validation / Evidence |
| --- | --- | --- | --- | --- |
| ENG-CODE-001 | DEC-02-001 | Código alterado legível, responsabilidades coerentes, sem código morto novo e sem complexidade injustificada | Developer / Reviewer | Revisão do diff e análise estática disponível |
| ENG-CODE-002 | DEC-02-001 | Tratamento adequado de erros e contratos claros nas fronteiras alteradas | Developer / Reviewer | Revisão dos caminhos de erro / testes relevantes |
| ENG-ARCH-001 | DEC-02-002 | Arquitetura e dependências aprovadas preservadas; alterações materiais autorizadas | Architect / Reviewer | Diff, desenho ou decisão aprovada |
| ENG-ARCH-002 | DEC-02-002 | Novas abstrações/dependências são justificadas pelo requisito e proporcionais | Architect | Comparação com alternativa mais simples / revisão |

## Stack e dados

| ID | Source | Applicability / critério de aprovação | Owner | Validation / Evidence |
| --- | --- | --- | --- | --- |
| ENG-STACK-001 | DEC-02-003 | Código é compatível com versões e configurações efetivas | Developer | Package/lockfiles, build/typecheck ou avaliação documentada |
| ENG-STACK-002 | DEC-02-003 | Perfis aprovados e convenções do projeto relevantes foram respeitados | Developer / Reviewer | Lint/formatação/revisão ou justificações |
| ENG-DATA-001 | DEC-02-004 | Contratos entre produtor e consumidor compatíveis ou alteração aprovada | Architect / QA | Contrato versionado e testes/revisão |
| ENG-DATA-002 | DEC-02-004 | Migrações com risco de perda de dados têm análise, salvaguardas e autorização específica | Architect / Developer | Plano, ensaio/recuperação e aprovação |
| ENG-DATA-003 | DEC-02-004 | Entrada externa validada; queries parametrizadas; integração trata erros pertinentes | Developer / Reviewer | Código e testes relevantes |

## Segurança e UI/UX

| ID | Source | Applicability / critério de aprovação | Owner | Validation / Evidence |
| --- | --- | --- | --- | --- |
| ENG-SEC-001 | DEC-02-005 | Nenhum segredo novo exposto no código/docs/logs alterados | Developer / Reviewer | Secret scan/revisão (com limites explícitos) |
| ENG-SEC-002 | DEC-02-005 | Autorização e mínimo privilégio aplicados nas fronteiras relevantes | Architect / Reviewer / QA | Testes de autorização, config ou revisão |
| ENG-SEC-003 | DEC-02-005 | Erros, falhas esperadas e riscos de recuperação críticos foram considerados | Developer / QA | Testes de falha, logs ou plano de recuperação |
| ENG-UX-001 | DEC-02-006 | Componentes e tokens existentes respeitados; layout aprovado preservado | Developer / UX Reviewer | Comparação visual real, quando necessária |
| ENG-UX-002 | DEC-02-006 | Regras de acessibilidade aplicáveis respeitadas | UX Reviewer / QA | Verificações automáticas e manuais pertinentes |

## Qualidade e rastreabilidade

| ID | Source | Applicability / critério de aprovação | Owner | Validation / Evidence |
| --- | --- | --- | --- | --- |
| ENG-QUAL-001 | DEC-02-007 | Testes selecionados cobrem requisitos e riscos pertinentes; resultados reais declarados | Developer / QA | Comandos/CI logs + resultados |
| ENG-QUAL-002 | DEC-02-007 | Regressões relevantes consideradas e verificadas proporcionalmente | QA / Reviewer | Testes, análise de impacto ou evidência |
| ENG-QUAL-003 | DEC-02-007 | Alterações relevantes de observabilidade/manutenção seguem o âmbito e não expõem dados | Developer / Reviewer | Diff, execução e registos sem segredos |
| ENG-COMP-001 | DEC-02-008 | Controlos pertinentes selecionados, estados registados e bloqueios não ignorados | Orchestrator | Compliance Report / PR / handoff |

## Como aplicar

1. **GATE-01 — Ready to Execute:** listar controlos relevantes (incluindo os condicionais ativados), severidade ajustada pelo risco e método de verificação.
2. **GATE-02 — Implementation Complete:** executar verificações pertinentes e guardar evidência; declarar `Blocked/Not Run` se impossibilitado.
3. **GATE-03 — Review Complete:** assegurar revisão independente quando exigida; tratar falhas e divergências.
4. **GATE-04 — Authorized Delivery:** reunir resultados, riscos residuais e aprovação de entrega aplicável.

`Not Applicable` só para controlos efetivamente irrelevantes, com breve motivo quando não óbvio. `Not Run` não é `Passed`; não conceder aprovação com bloqueio obrigatório em aberto. Exceções só quando admissíveis e autorizadas, registando risco residual.

## Engineering Compliance Report — template mínimo

```text
Task / Project / Branch / Commit:
Stack / Version / Approved scope:
Risk assessment:
Applicable ENG control IDs + severity:
For each control: Result + actual evidence reference:
N/A + reason:
Failed / Blocked / Not Run:
Independent review (if required):
Known limitations and residual risks:
Owner / Escalation / Required approval:
Overall: Implemented | Verified | Approved | Delivered (state with evidence)
```

Não copiar resultados exemplificativos como se fossem testes executados. O relatório pode ser apenas uma secção de PR ou handoff.
