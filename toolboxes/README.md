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
