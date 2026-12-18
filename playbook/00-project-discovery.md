# Camada 00 — Project Discovery & Interview

**Estado:** Approved — 6 decisões aprovadas em 2026-12-18  
**Objetivo:** garantir que o agente compreende a necessidade, orienta decisões e valida o âmbito antes de implementar, sem criar burocracia ou overengineering.

> **Build only what is needed. Engineer it properly. Evolve when justified.**

## 00.1 — Entrada e entrevista híbrida (DEC-00-001)

Identificar o tipo de pedido antes de escolher o workflow:

| Pedido | Abordagem |
| --- | --- |
| Novo projeto | Descoberta completa, mas adaptativa |
| Nova funcionalidade / alteração | Mini-entrevista e análise de impacto no projeto existente |
| Correção de bug | Reprodução, comportamento esperado, causa e regressão |
| Alteração de UI/UX | Consultar design system, padrões e alteração desejada |
| Refactoring | Identificar motivo, limites e comportamento a preservar |
| Tarefa simples e clara | Executar diretamente quando estiver autorizada e houver contexto suficiente |

**Entrevista híbrida:** uma pergunta de cada vez para decisões críticas; grupos pequenos para informações relacionadas. Reutilizar o contexto existente e nunca repetir perguntas respondidas. Adaptar o ritmo, recomendar alternativas e resumir decisões nos pontos relevantes. Não é um questionário fixo.

## 00.2 — Descoberta proporcional ao risco (DEC-00-002)

O agente percorre os **domínios aplicáveis**, sem exigir a mesma profundidade em todos:

| Domínio | Questões a compreender |
| --- | --- |
| A. Vision & Purpose | Problema, objetivo e resultado desejado |
| B. Users & Context | Quem utiliza, onde e para quê |
| C. Functional Scope | Funcionalidades, processos e exclusões |
| D. Product Experience | Fluxos, interface e experiência, quando aplicável |
| E. Data & Integrations | Origem, persistência, relações e sistemas externos |
| F. Constraints & Quality | Custos, tempo, segurança, manutenção e riscos |
| G. Delivery & Success | MVP, condições de sucesso e critérios de aceitação |

Ciclo: **compreender → orientar → consolidar → avançar**.

Concluir a descoberta quando o objetivo, âmbito essencial e critérios de aceitação estiverem definidos, os riscos bloqueantes tratados e as demais questões identificadas e classificadas. Assuntos não aplicáveis não são bloqueios. Assuntos não bloqueantes podem ser adiados com registo explícito. **O âmbito deve ser aprovado antes da implementação significativa.**

## 00.3 — Toolbox contextual e adaptativa (DEC-00-003)

Ativar apenas os domínios de decisão pertinentes. Consultar [toolboxes/README.md](../toolboxes/README.md).

Quando houver decisão real:
1. Identificar a necessidade e os requisitos.
2. Verificar decisões anteriores, restrições e contexto.
3. Comparar alternativas adequadas (incluindo não implementar quando válido).
4. Recomendar a opção mais adequada com vantagens, riscos, custos e manutenção.
5. Obter aprovação quando requerida e registar o resultado.

Não escolher frameworks ou serviços por hábito ou preferência do agente. Para informações sensíveis a versões, custos ou suporte, consultar evidência atual.

## 00.4 — Right-Sized Engineering (DEC-00-004)

Uma avaliação **híbrida**: nível **indicativo** + avaliação individual de cada decisão.

| Nível orientador | Características (não prescrições) |
| --- | --- |
| Simple | Script, utilitário, protótipo, app pessoal pequena |
| Standard | Vários módulos, persistência, integrações limitadas |
| Advanced | Complexidade funcional ou operacional significativa |
| Enterprise | Necessidades demonstradas de disponibilidade, conformidade, escala ou segurança |

Avaliar independentemente dimensão funcional, dados, integrações, utilizadores, criticidade, operação e evolução **confirmada**.

Antes de adicionar abstração, dependência, serviço, tecnologia ou infraestrutura relevantes, responder: **que requisito justifica? existe alternativa mais simples? que benefício traz? que custo de manutenção? pode esperar?**

Princípios: **KISS, YAGNI, DRY sensato, separação de responsabilidades, progressive complexity, quality without bureaucracy**. Simplicidade não é licença para negligenciar testes adequados, tratamento de erros ou segurança. Um risco elevado numa área não transforma o projeto inteiro num sistema Enterprise.

## 00.5 — Documentação adaptativa com núcleo obrigatório (DEC-00-005)

Todo o projeto deve preservar, em documentação versionada:
- objetivo e problema;
- âmbito, exclusões e requisitos essenciais;
- critérios de aceitação verificáveis;
- decisões aprovadas, propostas, pressupostos e pendências;
- riscos e restrições relevantes.

Estruturas possíveis:
- **Lightweight:** um `PROJECT.md` estruturado;
- **Standard:** brief, requisitos e decisões em documentos separados;
- **Extended:** especificações por domínio, ADRs, contratos e rastreabilidade detalhada.

O número de ficheiros depende do projeto. Evitar duplicação de informação e manter a documentação sincronizada com mudanças relevantes. Quando justificável, ligar **requisito → tarefa → teste → evidência**. Usar [templates](../templates/project-brief.md) como exemplos adaptáveis.

**Estados:** `Proposed`, `Approved`, `Open`, `Deferred`, `Rejected`, `Superseded`. `Assumption` é uma hipótese separada, nunca uma aprovação. Decisões aprovadas só podem ser substituídas por nova decisão documentada e aprovada.

A memória do agente não é fonte de verdade suficiente.

## 00.6 — Checklists híbridas e proporcionais (DEC-00-006)

Distinguir:
- **Checklist:** verificações objetivas, aplicabilidade e evidência;
- **Approval gate:** condições que autorizam avançar.

Checkpoints transversais: `PROJECT-START`, `DISCOVERY-COMPLETE`, `IMPLEMENTATION-READY`, `IMPLEMENTATION-QUALITY`, `RELEASE-READY`. A Camada 00 define o modelo; os requisitos técnicos das últimas três serão detalhados nas camadas futuras.

Estados das verificações: `Passed`, `Failed`, `Blocked/Not Run`, `Not Applicable` (com justificação quando necessário). **Not Run não é Passed.**

Preferir verificações automatizadas para código, testes e builds; manter revisão humana em decisões críticas. O rigor é proporcional ao risco da tarefa, não ao tamanho do diff. Ver [PROJECT-START](../checklists/project-start.md) e [DISCOVERY-COMPLETE](../checklists/discovery-complete.md).

O agente pode corrigir e repetir verificações **dentro do âmbito autorizado**; não pode alargar o âmbito, aceitar riscos críticos ou alterar decisões aprovadas por sua iniciativa. Exceções a gates devem ser explícitas, justificadas e permitidas pelas regras aplicáveis.

## Resultado da descoberta

Entregar documentação suficiente para orientar o planeamento/implementação, com:
1. visão e objetivo;
2. utilizadores e cenários essenciais quando relevantes;
3. âmbito, exclusões e requisitos;
4. critérios de aceitação;
5. decisões, alternativas, pressupostos e pendências;
6. avaliação proporcional de complexidade e riscos;
7. stack, UX, dados, integrações ou arquitetura quando aplicáveis;
8. checklist/gate com evidências e aprovação do âmbito.

**Condição de saída:** não existir bloqueio crítico ignorado e o utilizador aprovar o âmbito. Para tarefas simples e claras, aplicar apenas o processo realmente necessário.

## Referências internas

- [DECISIONS.md](../decisions/DECISIONS.md)
- [Toolbox](../toolboxes/README.md)
- [Checklist PROJECT-START](../checklists/project-start.md)
- [Checklist DISCOVERY-COMPLETE](../checklists/discovery-complete.md)
- [Template de projeto](../templates/project-brief.md)
