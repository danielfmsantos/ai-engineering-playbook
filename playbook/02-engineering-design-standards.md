# Camada 02 — Engineering & Design Standards

**Estado:** Approved — `DEC-02-001` a `DEC-02-008` (19–20/12/2026).  
**Âmbito:** princípios de qualidade e regras de engenharia reutilizáveis. A [Camada 00](00-project-discovery.md) governa descoberta; a [Camada 01](01-engineering-governance.md) governa autonomia, papéis, mudanças e gates. As Camadas 03–04 ainda não aprovadas tratarão workflows e execução técnica da entrega.

> **Build only what is needed. Engineer it properly. Verify what matters.**

## Interpretação e aplicabilidade

Os princípios gerais são universais; as **obrigações técnicas concretas aplicam-se apenas quando a tecnologia, risco ou funcionalidade correspondente existe**. Não criar mecanismos, autenticação, infraestrutura ou artefactos documentais apenas para satisfazer um exemplo.

- **MUST**: requisito aplicável, salvo exceção expressamente permitida e autorizada; não pode contrariar restrições superiores.
- **SHOULD**: recomendação padrão; desvio exige justificação proporcional.
- **MAY**: opção disponível, não obrigação.

Um `MUST` fora do seu domínio de aplicabilidade é `Not Applicable`, não `Failed`. A severidade `Blocking` é independente da classificação de risco Low/Medium/High/Critical da [Camada 01](01-engineering-governance.md).

## 02.1 — Universal Core + Stack-Specific Standards (DEC-02-001)

**Universal Engineering Core:**
- Clareza e legibilidade: nomes expressivos, funções/módulos coesos, responsabilidade identificável.
- KISS e YAGNI: não introduzir abstrações, camadas, serviços ou requisitos especulativos.
- DRY **sensato**: evitar duplicação prejudicial; não criar abstração prematura apenas por repetição superficial.
- SOLID e outros princípios **quando adequados** ao paradigma e ao problema, nunca como checklist cega.
- Lógica, erros e limites de responsabilidade explícitos; código morto introduzido deve ser evitado.
- Manutenção e testabilidade proporcionais, sem sacrificar correção para reduzir linhas.

Regras idiomáticas de frameworks/linguagens complementam o núcleo, sem prevalecer automaticamente sobre decisões aprovadas do projeto. Perfis de stack não são seleção de stack.

## 02.2 — Architecture Principles + Adaptive Profiles (DEC-02-002)

**A arquitetura segue os requisitos. A estrutura segue as responsabilidades. A complexidade exige justificação.**

- Preferir coesão elevada, acoplamento reduzido, limites claros, direção controlada das dependências e ausência de ciclos injustificados.
- Para novo projeto, comparar a estrutura mais simples viável com perfis de referência; não impor Clean Architecture, DDD, microservices ou pastas standard sem requisito.
- Para projeto existente, preservar estrutura, contratos e arquitetura aprovados. Mudanças estruturais materiais requerem análise de impacto e autorização segundo `DEC-01-004`.
- Dimensionar proposta arquitetural: explicação breve para simples; módulos/fluxos para standard; contratos, riscos e ADRs quando necessários.
- Registar **o que não será construído** e a razão quando isso previne complexidade especulativa.

Perfis arquiteturais descrevem **componentes, responsabilidades e dependências**; os perfis tecnológicos da secção 02.3 descrevem **práticas específicas da linguagem/framework**. Não confundir os dois.

## 02.3 — Adaptive & Version-Aware Technology Profiles (DEC-02-003)

- Identificar linguagens, frameworks, versões realmente instaladas e configurações antes de aplicar regras.
- Respeitar convenções idiomáticas pertinentes e contratos públicos; automatizar lint, formatação e typecheck **quando ferramentas estiverem disponíveis e fizerem sentido**.
- Não impor upgrades, dependências, patterns ou geradores apenas porque são recentes/populares.
- Verificar compatibilidade e suporte em fontes atuais quando a decisão depende de versões, segurança ou API.
- Aplicar perfis aprovados relevantes ao projeto; propostas para novos perfis ficam `Proposed` até validação.

Cada perfil deve conter aplicabilidade, versões, convenções, anti-patterns, critérios para dependências, verificações, exceções e revisão. Usar o [template](../templates/technology-profile.md); ver [standards/README.md](../standards/README.md). Perfis como TypeScript, React, Python, C#/.NET e SQL são **candidatos**, ainda não documentos aprovados nem stacks obrigatórias.

## 02.4 — Contract-First & Risk-Based Data Engineering (DEC-02-004)

- **Persistência segue requisitos**: ficheiros locais, SQLite, bases de dados de servidor ou outra solução só quando o modelo, volume, concorrência, integridade e operação o justificarem.
- Definir fonte de verdade de cada dado e regras apropriadas de identidade, relações, validação e integridade.
- Quando existe fronteira entre produtor/consumidor, explicitar antes da implementação: inputs, outputs, tipos, campos opcionais, erros, formatos temporais, autorização, compatibilidade e paginação quando pertinente.
- `Contract-First` não obriga toda a tarefa a criar OpenAPI nem a introduzir uma API inexistente. O contrato pode ser breve, mas deve ser inequívoco para os consumidores.
- Migrar esquemas/dados com avaliação de compatibilidade e consumidores. Em risco de perda de dados, requerer salvaguardas, ensaio/recuperação e autorização específica; não presumir rollback seguro.
- Integrações: tratar falhas esperadas, timeouts e retries **apenas quando seguros**; avaliar idempotência e duplicação de efeitos quando relevante.
- Validar dados em fronteiras de confiança, parametrizar queries com entradas externas e nunca expor segredos em logs.

Para alterações materiais, registar decisão, alternativas, impacto e critérios de validação de forma proporcional.

## 02.5 — Security Baseline + Risk-Adaptive Controls (DEC-02-005)

**Segurança básica não é opcional; a implementação dos controlos é proporcional ao risco e à aplicabilidade.**

Baseline aplicável:
- configurações seguras por defeito e menor privilégio possível;
- validação nas fronteiras de confiança; tratamento seguro de erros;
- segredos fora do código-fonte, do repositório e dos relatórios;
- proteção e minimização de dados sensíveis; dependências adequadas e analisadas quando necessário;
- autenticação e autorização **quando existem identidades/permissões**; enforcement na fronteira de confiança, não apenas ocultação de UI;
- em aplicações multicliente/multiutilizador, isolamento e autorização de dados efetivos;
- proteção de estado e recuperação quando existe risco relevante de perda.

Aprofundar controlos conforme **sensibilidade dos dados, exposição, acesso, impacto de falha e recuperabilidade**. Projetos locais/offline não precisam de login por defeito; sistemas expostos ou críticos podem exigir análises de ameaças, auditoria, testes de recuperação e controlos adicionais.

A fiabilidade requer tratamento explícito de falhas esperadas, timeouts quando necessário, retries seguros, integridade de operações críticas e diagnóstico proporcional. Não impor sempre redundância, filas, circuit breakers ou monitorização distribuída.

Riscos críticos conhecidos devem ser comunicados e escalados; agentes não os aceitam unilateralmente.

## 02.6 — Governed Design System + Adaptive UI Standards (DEC-02-006)

> **One product. One visual language. Consistent interactions. Accessible by design.**

A um produto com UI aplicam-se, na medida relevante:
1. **Foundations**: paleta, tipografia, espaçamento, raios, elevação e ícones coerentes.
2. **Design tokens** semânticos quando valores recorrentes/temas justificarem centralização.
3. **Componentes**: reutilizar existentes antes de duplicar; não criar biblioteca genérica para uma ocorrência isolada.
4. **Interaction patterns**: estados loading, empty, error, success, disabled, feedback, navegação e confirmação de ações destrutivas.
5. **Page/layout patterns** e fluxos: consistência responsiva, visualização de dados compreensível e hierarquia clara.
6. **Acessibilidade desde a conceção**: teclado, foco, semântica, labels, erros, contraste e tecnologias de apoio. WCAG 2.2 AA pode servir como referência padrão web aplicável; obrigações legais/contratuais prevalecem.
7. **Approved Visual Reference**: layout/mockup/screenshot aprovado governa a fidelidade. Verificar resultado real e escalar incompatibilidades, inclusive com acessibilidade. Não declarar conformidade visual apenas por inspeção do código.

O UX Reviewer verifica; o Developer implementa; o Orchestrator coordena; alterações significativas do design exigem aprovação adequada. Documentação do design varia de tema simples a catálogo de componentes apenas quando justificado.

Projetos sem UI não recebem checklists visuais.

## 02.7 — Risk-Based Quality Engineering (DEC-02-007)

**Testar o que importa, observar o que pode falhar e demonstrar o que foi verificado.**

- Selecionar unit, integration, contract, end-to-end, visual, accessibility, security e performance tests **segundo requisitos/risco**; não impor todos os tipos a todas as tarefas.
- Testes devem ser determinísticos, legíveis, com assertions relevantes e orientados a comportamento público, reduzindo fragilidade perante refactoring legítimo.
- Analisar regressões em comportamentos existentes afetados; acrescentar testes de caracterização quando a alteração o justificar.
- Cobertura pode apoiar avaliação, mas não certifica correção; não estabelecer percentagem universal obrigatória.
- Observability: logging proporcional sem dados sensíveis; métricas/tracing quando a complexidade operacional o justificar; retenção e acesso adequados.
- Maintainability: código coeso, dependências controladas, documentação relevante sincronizada, reprodução de build/testes e dívida técnica identificada. Melhorias adicionais não são autorização para alterar âmbito.

**Estados distintos:** `Implemented` (feito), `Verified` (controlos relevantes executados satisfatoriamente), `Approved` (autoridade concedeu aprovação) e `Delivered` (entregue por processo autorizado). O resultado pode estar implementado e ainda não verificado ou aprovado.

## 02.8 — Adaptive Engineering Compliance Framework (DEC-02-008)

Compor verificações:
- **Universal**: legibilidade, âmbito técnico, práticas essenciais e qualidade aplicável;
- **Stack-specific**: versões, lint, typecheck/build, convenções da stack;
- **Context-specific**: dados, UI/UX, segurança, integração, riscos, regressão.

Cada controlo exige `ID`, `Source`, `Applicability`, `Severity`, `Validation`, `Evidence`, `Owner`, `Result`; a checklist canónica é [engineering.md](../checklists/engineering.md).

Resultados `Passed`, `Failed`, `Blocked/Not Run`, `Not Applicable`. Evidência de lint não prova todos os princípios de Clean Code; varredura automática não substitui revisão manual quando exigida.

**Integração, não duplicação:**
- GATE-01 (Ready to Execute): escolher standards e verificações aplicáveis.
- GATE-02 (Implementation Complete): registar evidências técnicas efetivamente produzidas.
- GATE-03 (Review Complete): confirmar revisão independente quando exigida e tratar bloqueios.
- GATE-04 (Authorized Delivery): fornecer resultados e aprovações para entrega, sem criar um gate novo.

O relatório pode fazer parte do PR/handoff; não exige ficheiro por tarefa. A [Camada 04](../ROADMAP.md) detalhará execução automatizada, CI e release, ainda por aprovar.

## Clarificações de consistência entre decisões

1. **Universal vs local:** standards específicos complementam, sem contrariar decisões aprovadas; conflitos seguem `DEC-01-003`.
2. **Clean Code vs Minimal Diff:** menor intervenção **correta e sustentável**, sem refactoring oportunista.
3. **Architecture profile vs Technology profile:** o primeiro define limites/responsabilidades, o segundo convenções idiomáticas; ambos devem ser coerentes.
4. **Contract-First vs simplicidade:** clareza nas fronteiras, formalização proporcional; não criar APIs ou serviços apenas para ter contrato.
5. **Security vs Right-Sized:** baseline aplicável é obrigatória; complexidade de implementação depende de exposição/risco.
6. **Design Fidelity vs Accessibility:** identificar conflito e escalar, não redesenhar ou ignorar requisitos silenciosamente.
7. **Testing vs velocidade:** não omitir controlos obrigatórios e não apresentar `Not Run` como sucesso.
8. **Engineering vs Governance Gates:** controlos `ENG-*` alimentam gates `GATE-01..04`, sem processo paralelo.

## Referências

- [DECISIONS.md](../decisions/DECISIONS.md)
- [Camada 00](00-project-discovery.md)
- [Camada 01](01-engineering-governance.md)
- [Catálogo de standards](../standards/README.md)
- [Checklist de engenharia](../checklists/engineering.md)
- [Template de perfil tecnológico](../templates/technology-profile.md)
