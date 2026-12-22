# Decision Support Toolbox — Catálogo contextual

**Estado:** mecanismo de utilização aprovado em `DEC-00-003`. As categorias abaixo são um catálogo de apoio, **não um percurso obrigatório** nem escolhas de stack aprovadas.

## Categorias disponíveis

| Categoria | Ajuda a decidir |
| --- | --- |
| A. Product & Scope | Objetivos, MVP, priorização, valor e viabilidade |
| B. Architecture | Modularidade, camadas, APIs e organização |
| C. Data & Storage | Persistência, ficheiros, bases de dados, migrações e sincronização |
| D. UI/UX & Design | Design system, componentes, navegação e acessibilidade |
| E. Development & Engineering | Linguagens, frameworks, bibliotecas e padrões |
| F. Security & Compliance | Autenticação, autorização, segredos, privacidade e obrigações |
| G. Testing & Quality | Testes, lint, análise estática e regressões |
| H. Infrastructure & Delivery | Local/cloud, deployment, observabilidade e custos |

## Procedimento de decisão

1. **Necessidade:** qual requisito exige uma escolha?
2. **Contexto:** há decisões aprovadas, custos, prazos, dados, restrições ou ferramentas existentes?
3. **Alternativas:** comparar as soluções realmente aplicáveis, incluindo **não adicionar nada**.
4. **Recomendação:** mostrar adequação, trade-offs, esforço de implementação, operação, segurança e reversibilidade.
5. **Decisão:** identificar como `Proposed`, `Approved`, `Deferred` ou `Open` conforme o resultado; documentar decisões relevantes.

**Regras:** requirements-first, technology-neutral, simplicity-first, evidence-based quando a atualidade importa, e respeito pelas decisões já aprovadas.

## Exemplo de análise (ilustrativo, não prescritivo)

Necessidade: guardar uma lista pequena de jogos para uso pessoal e local.

| Alternativa | Quando pode servir | Limitação típica |
| --- | --- | --- |
| JSON local | Dados simples, poucas operações e um utilizador | Relações, consultas e concorrência limitadas |
| SQLite | Dados relacionais locais, consultas e transações | Exige modelação e gestão de migrações |
| PostgreSQL | Serviço partilhado, acesso concorrente ou requisitos relacionais mais exigentes | Maior operação e infraestrutura |

Se JSON satisfizer os requisitos, não é necessário adotar uma base de dados de servidor. A evolução só deve ser proposta perante necessidades demonstradas.

## Regras de utilização

- Não interromper uma entrevista com listas extensas de tecnologias irrelevantes.
- O utilizador pode pedir o catálogo completo ou uma categoria específica.
- Verificar documentação e suporte atuais quando a decisão depende de versões, preços ou segurança.
- Não tratar exemplos da Toolbox como uma aprovação de tecnologia.

## Ativação operacional de capacidades (Camada 03.3)

A [Camada 03](../playbook/03-agent-toolbox-workflows.md) concretiza a **seleção operacional de ferramentas**. Não confundir esta secção com o catálogo de **apoio à decisão** de DEC-00-003 acima: o primeiro ajuda a decidir *que domínio analisar*; a capacidade operacional define *que operação é necessária*, *que ferramenta autorizada a executa* e *como confirmar o resultado*.

### Categorias conceptuais de capacidades

| Categoria | Operações possíveis |
| --- | --- |
| Knowledge & Research | Consultar documentação, pesquisar fontes e verificar informação |
| Repository Operations | Inspecionar código, histórico, branches, commits e PRs autorizados |
| Code Engineering | Editar código, executar comandos, build/lint/typecheck |
| Testing & QA | Executar verificações, recolher evidências e comparar com aceitação |
| Data & Database | Ler ou alterar dados mediante autorização e salvaguardas |
| UI/UX & Browser | Inspecionar interfaces e validar interações/visuais |
| Documentation | Criar e atualizar documentos e decisões aprovadas |
| Delivery & Infrastructure | Preparar artefactos, configuração e operações de entrega autorizadas |

Categorias são **possibilidades**, não ferramentas a instalar, nem acesso pressuposto a sistemas externos.

### Capability Contract — campos

\`Capability ID\`, \`Purpose\`, \`Inputs\`, \`Outputs\`, \`Providers\`, \`Prerequisites\`, \`Permissions\`, \`Risk Level\`, \`Verification\` e \`Fallback\`. Adaptar extensão ao contexto; não é necessário um documento individual por capacidade.

**Exemplo conceptual — \`CAP-REPO-READ\`**: inspecionar ficheiros e histórico de um repositório, com provider Git local ou conector disponível; acesso read-only autorizado; confirmar branch/commit e conteúdo efetivamente consultado. Provider indisponível implica fallback seguro ou limitação declarada, não resultado inventado.

### Regras de seleção

1. Identificar a operação realmente necessária a partir do Task Contract.
2. Escolher as capacidades mínimas; descobrir providers efetivamente disponíveis.
3. Avaliar adequação, simplicidade, compatibilidade, segurança e permissões.
4. Selecionar provider sem confundir disponibilidade com autorização.
5. Executar apenas operações autorizadas e confirmar resultados com evidência.
6. Se indisponível, escolher fallback seguro ou indicar bloqueio/limitação.
7. Registar ações materiais e limitações em handoff ou PR, quando útil.

**Read / Write / External / Destructive** é uma categorização operacional, não uma classificação definitiva de risco: leitura de dados sensíveis pode ser mais arriscada do que escrita local reversível. Riscos e autorizações seguem [DEC-01-002](../playbook/01-engineering-governance.md).

**Não instalar ferramentas nem serviços por antecipação.** Não apresentar avaliação estática como teste visual executado, nem consulta de ficheiros como ação concluída num sistema externo.
