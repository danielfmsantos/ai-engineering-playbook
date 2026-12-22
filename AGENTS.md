# Agent instructions — AI Engineering Playbook

> Entrada curta para agentes que **editam este repositório**. As especificações e as decisões aprovadas são a fonte de verdade; não copiar todo o conteúdo para este ficheiro.

## Antes de alterar

1. Ler [README.md](README.md), [decisions/DECISIONS.md](decisions/DECISIONS.md) e a documentação da camada afetada.
2. Identificar o âmbito exato da tarefa e distinguir decisões **Approved** de propostas.
3. Confirmar se a tarefa pede **planeamento** ou **implementação**. Em modo de planeamento, não alterar ficheiros.
4. Inspecionar o conteúdo existente, evitando duplicações e instruções contraditórias.
5. Aplicar a [governação da Camada 01](playbook/01-engineering-governance.md): respeitar o papel, a autonomia e o âmbito autorizado; usar handoff e checklist apenas quando relevantes.
6. Consultar a [Camada 02](playbook/02-engineering-design-standards.md), ativar apenas os standards de engenharia pertinentes e registar as verificações efetuadas conforme a [checklist](checklists/engineering.md).
7. Em execução autorizada, aplicar as decisões **03.1–03.7** da [Camada 03](playbook/03-agent-toolbox-workflows.md): contrato da tarefa, capacidades mínimas, skills relevantes, dependências e handoffs quando necessários. Aplicar apenas os controlos `WF-*` pertinentes da [checklist de workflow](checklists/workflow.md), com evidências reais.

## Regras permanentes

- Usar pt-PT em conteúdo explicativo; preservar identificadores técnicos e nomes de ficheiros aprovados.
- Não alterar nem reinterpretar silenciosamente decisões aprovadas; propor uma nova decisão, com justificação, se for necessário revê-las.
- Não inventar requisitos, validações, aprovações, contexto de projeto ou resultados de testes.
- Aplicar **Right-Sized Engineering**: preferir documentos e processos simples e úteis; não criar estruturas especulativas.
- Manter o núcleo documental: objetivo, âmbito, requisitos essenciais, decisões e critérios de aceitação.
- Não apresentar exemplos ou recomendações como regras aprovadas, nem promover automaticamente propostas a **Approved**.
- Não introduzir informações confidenciais num repositório público.
- Atualizar ligações e referências cruzadas quando um ficheiro ou identificador mudar.
- Respeitar o âmbito autorizado e não modificar partes não relacionadas; evitar refactoring oportunista.
- Distinguir execução, verificação técnica independente e aprovação do utilizador.
- Em conflitos materiais, identificar a fonte canónica, verificar aplicabilidade e escalar sem substituir decisões silenciosamente.
- Não declarar gates, revisões independentes ou testes como aprovados sem evidência; declarar `Blocked/Not Run` quando não executados.

## Ao entregar

- Resumir ficheiros alterados, decisões respeitadas e verificações **efetivamente executadas**.
- Informar verificações não realizadas, impedimentos e pontos pendentes.
- Para novas decisões, utilizar [templates/decision-record.md](templates/decision-record.md) e atualizar [decisions/DECISIONS.md](decisions/DECISIONS.md) **apenas após aprovação explícita**.
- Para a Camada 00, seguir [playbook/00-project-discovery.md](playbook/00-project-discovery.md).
- Para a Camada 01, seguir [playbook/01-engineering-governance.md](playbook/01-engineering-governance.md) e a [checklist](checklists/governance.md).
- Para a Camada 02, seguir [playbook/02-engineering-design-standards.md](playbook/02-engineering-design-standards.md), o [catálogo](standards/README.md) e os controlos técnicos aplicáveis.
- Para a Camada 03, seguir as decisões aprovadas em [playbook/03-agent-toolbox-workflows.md](playbook/03-agent-toolbox-workflows.md), reutilizando os [templates de contexto](templates/agent-context.md) e [handoff](templates/agent-handoff.md). Task Contract, Skill Definition e Workflow Plan são templates opcionais, não exigências de ficheiros por tarefa. A [checklist de workflow](checklists/workflow.md) complementa governação e engenharia sem criar novos gates ou relatórios obrigatórios.

Perfis tecnológicos e skills concretas, adapters de ferramentas e infraestrutura de orquestração não ficam aprovados por estes modelos; a **Camada 04** continua pendente. Não antecipar mecanismos específicos de CI/CD, testes de entrega ou gates adicionais. O processo de governação do Playbook não se sobrepõe às regras superiores da plataforma ou da ferramenta.
