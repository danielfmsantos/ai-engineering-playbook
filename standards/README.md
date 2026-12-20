# Standards — Catálogo e política de ativação

**Fonte canónica:** [Camada 02](../playbook/02-engineering-design-standards.md) e decisões `DEC-02-001..008`. Este índice **não estabelece** uma stack tecnológica obrigatória.

## Como ativar standards num projeto

1. Identificar os requisitos, âmbito e decisões aprovadas.
2. Consultar linguagens, frameworks e **versões efetivas** no projeto; não assumir versões recentes.
3. Aplicar os princípios universais de `DEC-02-001`.
4. Ativar somente perfis tecnológicos **existentes e aprovados** relevantes, caso disponíveis.
5. Registar convenções locais aprovadas; se houver conflito material, aplicar a [Camada 01](../playbook/01-engineering-governance.md).
6. Selecionar os controlos aplicáveis em [engineering.md](../checklists/engineering.md), com risco e evidência.

## Estado atual

| Tipo | Conteúdo | Estado |
| --- | --- | --- |
| Universal Engineering Core | [Camada 02, secção 02.1](../playbook/02-engineering-design-standards.md) | Approved |
| Arquitetura adaptativa | [Camada 02, secção 02.2](../playbook/02-engineering-design-standards.md) | Approved |
| Technology Profile schema | [Template](../templates/technology-profile.md) | Template disponível |
| TypeScript / JavaScript | Perfil a detalhar | **Not authored / Not approved** |
| React | Perfil a detalhar | **Not authored / Not approved** |
| Python | Perfil a detalhar | **Not authored / Not approved** |
| C# / .NET | Perfil a detalhar | **Not authored / Not approved** |
| SQL | Perfil a detalhar | **Not authored / Not approved** |

Não criar diretórios vazios por tecnologia nem apresentar o template como se fosse um standard de framework aprovado.

## Campos que cada perfil deve incluir

`Status`, `Scope`, `Applies To`, `Supported Versions`, `Official Sources`, `Reviewed At`, `Conventions`, `Anti-Patterns`, `Dependencies`, `Verification`, `Exceptions` e `Owner`.

- Versões e fontes: usar evidência atual; não inventar compatibilidades.
- Separar `MUST` aplicável de `SHOULD` e `MAY`.
- Priorizar idiomaticidade e manutenção, não preferência de um agente.
- Seguir processos de aprovação e alteração para perfis novos/alterados.
- Não duplicar checklists globais dentro dos perfis; referenciar os controlos de engenharia correspondentes.

## Regra de composição

Projeto = requisitos e decisões aprovadas + Universal Core + perfis específicos relevantes e aprovados + convenções locais válidas + controlos contextuais. O perfil arquitetural não substitui o tecnológico.

**Princípio:** universal principles; technology-specific practices; consistent quality without rigidity.
