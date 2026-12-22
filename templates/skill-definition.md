# Skill Definition — [SKILL-ID / NAME]

> **Template conceptual; Status inicial: Proposed.** Não representa uma skill aprovada nem define um formato específico para ChatGPT, Codex, Claude Code ou outra ferramenta. Consultar [Camada 03.4](../playbook/03-agent-toolbox-workflows.md).

## Metadata (discovery: conteúdo mínimo)

- **Skill ID / Name:**
- **Purpose:** problema/procedimento específico que resolve.
- **Status:** Proposed / Approved / Deprecated / Superseded / Retired
- **Version / reviewed at / owner:**
- **Triggers / exclusions:** quando ativar e quando não ativar.
- **Applicable roles:**
- **Canonical standards / decisions:** referências, não duplicações.
- **Required capabilities / providers:** por capacidade; provider não é obrigatório quando há alternativas.

## Activation (carregar apenas quando selecionada)

- **Required context and source versions:**
- **Preconditions:** âmbito e autorização; ambiente.
- **Expected outputs / quality criteria:**
- **Escalation triggers / stop conditions:**

## Procedure (reutilizável e proporcional)

1. [Verificar pré-condições e fontes canónicas.]
2. [Executar apenas operações autorizadas.]
3. [Registar/verificar resultados relevantes.]

## Verification & Fallback

| Requirement | Method | Actual evidence / limitation |
| --- | --- | --- |
| ... | ... | Not Run |

- **Fallback:** alternativas seguras quando faltar capacidade, sem fingir equivalência.
- **Failure handling:**
- **Independent review requirement (se aplicável):** quem valida efetivamente.

## Portability & Change Control

- **Canonical definition:** este contrato lógico; não assumido como format native.
- **Optional adapters:** [ferramenta + formato + divergências conhecidas, quando definidos]
- **Compatibility and version constraints:**
- **Changes / supersedes / approval reference:**
- **Retirement or review triggers:**

**Progressive disclosure:** discovery → activation → execution/referências adicionais. **Não copiar os standards globais** para cada skill, não criar skill quando bastar um template ou instrução curta e não instalar providers especulativamente.
