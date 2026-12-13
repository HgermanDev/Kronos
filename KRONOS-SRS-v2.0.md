# KRONOS — Software Requirements Specification
**Versão 2.0 | 13/12/2026 | Product Owner: Hugo Germano**

**Estado:** baseline conceitual aprovada em 22 decisões; regras detalhadas e critérios de aceite propostos para refinamento. Este documento consolida a conversa de validação, não reproduz integralmente a especificação anterior, que não foi recuperada. Não constitui prova de implementação ou exclusividade competitiva.

## 1. Product vision (PV-001)
Sistema de planejamento estratégico pessoal adaptativo que auxilia o usuário a elaborar planos para conquistar e manter objetivos, decompondo-os em tarefas qualificáveis, mensurando resultados e propondo adaptações. Público inicial: o próprio Product Owner; expansão a usuários com múltiplos objetivos concorrentes. Hipótese de valor: integrar viabilidade, execução, resultados, adaptação, versionamento e simulação em um ciclo coerente. Validar mediante uso real e comparação com Amazing Marvin, Autelos, Motion, SkedPal, FlowSavvy e soluções de gestão de objetivos; a pesquisa anterior foi documental, não teste comparativo.

## 2. Escopo PS-001 (decisão 22-D)
MVP estratégico avançado: planejamento guiado, hierarquia flexível, qualificação configurável, indicadores independentes, análise temporal, agendamento híbrido e automático, execução cotidiana, adaptação assistida, histórico e versionamento completo com comparação e restauração, simulações temporais, persistência centralizada e segurança. Inclui TRIVIAs, indisponibilidade, prioridades manuais/herdadas, dependências informativas e objetivos de manutenção. Incrementos internos precedem a publicação.

Fora do MVP: IA generativa, qualificação multidimensional ponderada, recursos personalizados não temporais, prioridade dinâmica avançada, dependências restritivas e caminho crítico, tarefas condicionais geradas pelo sistema, sincronização offline, apps dedicados, criptografia ponta a ponta seletiva e gamificação avançada. A exclusão não elimina os requisitos da visão futura.

## 3. Requisitos funcionais e rastreabilidade
Cada seção referencia a decisão aprovada. Critérios de aceite (CA) são propostas testáveis, não resultados de testes. Regras derivadas precisam de refinamento quando sua implementação começar.

### RF-001 — Planejamento assistido (Q02-D)
MVP: usuário constrói plano manualmente com fluxo guiado e validações; evolução: geração e sugestões por IA sujeitas à aprovação. RA-001: núcleo determinístico independente de IA.
- CA: dado um objetivo, permitir cadastrar seu plano e identificar campos/restrições inválidos; nenhuma IA necessária.

### RF-002 — Hierarquia flexível (Q03-B)
Área → Objetivo → Fase → Meta → Tarefa → Ocorrência. Fase e meta opcionais; preservar semântica dos níveis. Área obrigatória foi proposta, não validada isoladamente. Cardinalidades exatas e possibilidade de múltiplos vínculos pendentes.
- CA: cadastrar tanto objetivo com fases/metas quanto objetivo diretamente associado a tarefas.

### RF-003 — Qualificação de resultados (Q04-D)
MVP: avaliação binária, quantitativa ou critérios de aceite por tarefa. Futuro: múltiplos indicadores, pesos e avaliação multidimensional. Motor extensível. Resultado esperado e observado registrados separadamente.
- CA: uma ocorrência executada com resultado 45/60 pode registrar 75% de cumprimento quantitativo sem alterar seu estado operacional. Limites, arredondamento, critérios de polaridade e superação de meta a definir.

### RF-004 — Progresso estratégico (Q05-D)
Separar KPI de processo (execução agregada) e KPI de resultado (indicadores independentes por entidade). Média simples é proposta inicial; pesos em evolução. Não inferir conquista pela execução nem inferir causalidade por divergência.
- CA: 100% de execução com resultado insuficiente não conclui objetivo; apresentar ambos os indicadores. Ausência de medição deve permanecer distinguível de zero.

### RF-005 — Viabilidade estratégica (Q06-C)
RN-V01–05: detectar insuficiência de capacidade, identificar entidades afetadas, apresentar alternativas e impactos estimados, solicitar aprovação. Alternativas: alterar prazo, escopo, disponibilidade ou prioridade. Capacidade agregada suficiente não garante encaixe temporal. Permissão de manter plano inviável ainda pendente.
- CA: demanda 28h e capacidade 20h no mesmo horizonte gera déficit de 8h; propor ajustes sem modificar plano vigente.

### RF-006 — Agendamento híbrido (Q07-C)
Manual, automático assistido e híbrido no MVP avançado. RN-A01–05: ocorrências fixas não deslocadas automaticamente; flexíveis redistribuídas mediante aprovação; respeitar indisponibilidades; excedentes permanecem sem agendamento; explicar falhas. Considerar duração, prioridade, prazo, frequência, recorrência e intervalos. Intervalo padrão e tolerância de 5 min são decisões recuperadas preliminarmente, a confirmar; não assumir redução de descanso.
- CA: proposta automática não sobrepõe blocos fixos/indisponíveis; ocorrências impossíveis ficam sem alocação; aplicar somente após aprovação.

### RF-007 — Adaptação estratégica (Q08-C)
RN-E01–06: identificar desvios de processo/resultado, impactos hierárquicos, recuperação possível, alternativas estratégicas, preservar original, exigir aprovação. Não acumular automaticamente atrasos. Manter histórico de ocorrência perdida separado da recuperação.
- CA: meta 10h, 2h executadas, 4h pendentes e 4h canceladas gera projeção de 6h e déficit de 4h, assumindo duração integral das pendentes; propor recuperação ou revisão, sem alteração silenciosa.

### RF-008 — Estados de ocorrência (Q09-C)
Pendente, Executada, Cancelada, Sem feedback. Estado operacional independente da qualificação. Sem feedback representa ausência de confirmação, não prova de não execução. Cada ocorrência resolvida independentemente; próxima entra na fila sem depender de resposta à anterior. Transições corretivas, feedback tardio e tolerâncias a especificar.
- CA: 35 min de uma sessão prevista de 60 min podem ser registrados como Executada com resultado parcial; expiração sem confirmação gera Sem feedback, não Cancelada.

### RF-009 — Conclusão validada (Q10-D)
RN-C01–06: execução integral não implica conquista; conclusão antecipada possível; confirmar quando critérios obrigatórios satisfeitos; revisar atividades remanescentes; propor revisão quando plano esgotado sem resultado; preservar histórico.
- CA: todos os critérios atingidos habilitam proposta de encerramento; antes de aprovação o objetivo permanece ativo. Atividades restantes não são apagadas silenciosamente.

### RF-010 — Classificação de atividades (Q11-C)
Strategic: vinculada a objetivo, feedback e indicadores; TRIVIA: cotidiana, independente, feedback configurável, sem KPI estratégico; Unavailability: bloqueio temporal sem feedback obrigatório. Todos podem recorrer e consumir capacidade, sem dupla contagem de blocos coincidentes.
- CA: indisponibilidade impede agendamento; TRIVIA ocupa tempo sem alterar progresso estratégico.

### RF-011 — Interface de execução (Q12-C)
RF-011.01–07: exibir próxima ocorrência pendente; resolução por gestos ou controles equivalentes; qualificação quando aplicável; expandir/recolher timeline; desabilitar gestos de resolução na timeline expandida; editar horários; atualizar próxima ocorrência após resolução. Proposta original: direita executa, esquerda cancela; menu Home, Agenda, Categorias, Indicadores, Perfil, Conquistas (gamificação avançada fora do MVP). Confirmação de cancelamento e acessibilidade a detalhar.
- CA: modo foco exibe uma ocorrência; timeline exibe atividades ordenadas e não permite resolução por gesto; voltar restaura foco; resolver atual avança fila.

### RF-012 — Prioridade híbrida (Q13-D)
RN-P01–05: prioridades em níveis hierárquicos, herança, sobrescrita manual, reavaliar viabilidade após alterações, justificar recomendações. MVP manual/herdada; futuro cálculo dinâmico por importância, urgência e restrições. Precedência, escala e desempate pendentes.
- CA: prioridade explicitamente alterada pelo usuário é preservada na proposta de agendamento, conforme regras de precedência a definir.

### RF-013 — Versionamento (Q14-D, escopo ampliado Q22-D)
RN-H01–06: registrar tempo e motivo, preservar plano original, simulações isoladas, aprovação para aplicar, restauração cria nova versão, histórico real imutável quanto a restauração. MVP inclui versões, comparação, simulação temporal e restauração; histórico básico é primeiro incremento. Definir granularidade e baseline de KPIs.
- CA: restaurar V1 a partir de V3 cria V4 sem apagar V2/V3 ou execuções; simular alteração não modifica plano vigente.

### RF-014 — Recursos (Q15-D)
RN-R01–06: unidade de medida, compartilhamento, insuficiência, reavaliação quando disponibilidade muda, não agregar unidades incompatíveis, aprovação de redistribuição. MVP temporal; futuro capital, competências, recursos configuráveis e simulação multidimensional.
- CA: alterar disponibilidade recalcula viabilidade de todos os objetivos afetados, sem aplicar redistribuição não aprovada.

### RF-015 — Dependências (Q16-D)
RN-D01–06: proibir autodependência e ciclos; dependência informativa alerta sem bloquear; futura restritiva impede execução; edição/remoção e reavaliação. MVP: cadastro, detecção de ciclos, alertas informativos; futuro: agendamento orientado a dependências, propagação e caminho crítico. A decisão original de não bloquear automaticamente é substituída apenas na evolução restritiva.
- CA: A→B→C→A é rejeitado; pré-requisito informativo pendente não bloqueia a ocorrência.

### RF-016 — Conquista e manutenção (Q17-D)
RN-M01–06: conquista possui critérios verificáveis; manutenção possui condição mensurável, não é incompleta por permanecer ativa; transição preserva histórico; desvios podem gerar propostas; tarefas condicionais exigem aprovação. MVP: dois tipos e indicadores de condição; evolução: conversão, detecção automatizada de desvios e tarefas condicionais.
- CA: objetivo de manutenção ativo com indicador dentro da faixa é apresentado como condição satisfeita, sem encerramento obrigatório.

## 4. Arquitetura e qualidade
- RA-001: núcleo independente de IA (Q02).
- RA-002 (Q18-D): web responsiva → PWA → avaliar apps dedicados; offline não obrigatório no MVP.
- RA-003 (Q19-D): protótipo local → backend e banco centralizados → sincronização offline. Separar domínio de persistência; migração íntegra; preservar histórico; evitar duplicidade por repetição de operações.
- RNF-001 (Q20-D): Privacy by Design e proteção avançada futura. MVP: autenticação, autorização por usuário, criptografia em trânsito e repouso, exportação, exclusão e backups testados. Privilégio mínimo, minimização, configurações protetivas, defesa em profundidade. Futuro: MFA, monitoramento avançado, E2EE seletiva após análise de compatibilidade.
- RA-004 (Q21-D): qualidade incremental baseada em criticidade; segurança, integridade, cálculos e algoritmos críticos testados desde início. Proposta: monólito modular; tecnologias não aprovadas definitivamente.

| ID | Meta ou requisito preliminar | Verificação proposta |
|---|---|---|
| RNF-002 | p95 até 500 ms em operações comuns | Benchmark com carga e ambiente a definir |
| RNF-003 | Integridade em falhas | Testes de falha e transações |
| RNF-004 | 99% disponibilidade mensal após publicação | Monitoramento; janela e exclusões a definir |
| RNF-005 | Resolver ocorrência simples em até 3 interações | Teste de usabilidade; definir contagem |
| RNF-006 | Buscar WCAG 2.2 AA | Auditoria de acessibilidade; alvo preliminar |
| RNF-007 | Separação de responsabilidades e ADRs | Code review |
| RNF-008 | Meta proposta de 80% de cobertura das regras de negócio | Definir denominador; testes de casos críticos independentemente da cobertura |
| RNF-009 | Multiusuário com isolamento | Teste de acesso cruzado; carga a definir |
| RNF-010 | Navegadores modernos desktop/mobile | Matriz de versões a definir |
| RNF-011 | Importação/exportação documentada | Teste de round trip |
| RNF-012 | Backup e restauração | Ensaio de recuperação; RPO/RTO a definir |
| RNF-013 | Logs sem exposição pessoal indevida | Revisão de logs e testes |

## 5. Modelo de domínio preliminar
Entidades candidatas: User, Area, Objective, Phase, Goal, Task, Occurrence, QualificationDefinition, ResultMeasurement, Indicator, CompletionCriterion, AvailabilityBlock, Dependency, PlanVersion, Scenario, ChangeRecord. Relações propostas: Task 1:N Occurrence; Objective 1:N Task (direta ou via Phase/Goal); Occurrence 0:N ResultMeasurement (MVP uma modalidade de qualificação); PlanVersion 1:N ChangeRecord (representação a definir). Ownership de todas as entidades pessoais por usuário. IDs estáveis, datas com fuso explícito e separação entre fatos de execução e projeções. Não é esquema definitivo de banco.

## 6. Roadmap interno (ordem proposta, sem estimativas comprometidas)
| Release | Entrega |
|---|---|
| 0.1 | Core Execution: tarefas, agenda manual, Home, estados e persistência local |
| 0.2 | Strategic Domain: hierarquia, classificação, critérios e modalidades |
| 0.3 | Performance: qualificação, indicadores e conclusão validada |
| 0.4 | Full Stack: API, banco, autenticação, migração |
| 0.5 | Feasibility: disponibilidade, demanda, restrições e dependências |
| 0.6 | Scheduling: automático e híbrido, prioridade manual/herdada |
| 0.7 | Adaptation: desvios, propostas e aprovação |
| 0.8 | Versioning: histórico, comparação, restauração |
| 0.9 | Simulation: cenários temporais isolados |
| 1.0 | MVP avançado integrado, validado, seguro e publicado |

## 7. Backlog inicial — Sprint 01 (proposta)
Sprint Goal: entregar uma primeira fatia vertical local: cadastrar uma tarefa, agendar ocorrência, visualizar próxima, resolver e persistir. Não é necessário concluir toda v0.1 na sprint. Datas propostas 14–27/12/2026; capacidade a confirmar conforme rotina e festas. Não comprometemos todas as histórias antes de estimar.

| ID | História / tarefa | Aceite mínimo | Rastreio |
|---|---|---|---|
| US-001 | Como desenvolvedor, iniciar repositório autoral | README com propósito, escopo e instruções; commits próprios | RA-004 |
| US-002 | Como usuário, visualizar próxima atividade | HTML semântico, layout responsivo, dados de exemplo, estado vazio | RF-011 |
| US-003 | Como usuário, criar tarefa e ocorrência | título válido, início/fim coerentes, identificador estável | RF-006/008 |
| US-004 | Como usuário, resolver ocorrência | executar/cancelar; atualizar fila cronológica; sem confundir resultado com estado | RF-008/011 |
| US-005 | Como usuário, recuperar meus dados ao recarregar | persistência local; sem dados reais sensíveis no protótipo | RA-003 |
| US-006 | Como usuário, expandir timeline | ordem cronológica; retornar ao foco; gestos desativados no expandido | RF-011 |
| US-007 | Como usuário, evitar horários conflitantes | rejeitar sobreposição conforme regra definida; limites testados | RF-006 |

Ordem inicial: US-001, US-002, US-003, US-004, US-005; US-006/007 conforme capacidade. DoD proposta: critérios de aceite atendidos; testes pertinentes e regressões executados; código compreendido pelo autor; sem segredos/dados pessoais no Git; commit descritivo; README atualizado quando necessário. Uma sessão termina com código, teste, decisão documentada ou impedimento registrado, não contagem de páginas.

### Primeira missão (US-001/002)
Criar repositório kronos (visibilidade a decidir), README, index.html, css/styles.css e js/app.js. Implementar uma Home estática com cabeçalho, card de próxima atividade, horário, categoria e controles de resolução (ainda não funcionais); validar em 360px e desktop, sem rolagem horizontal. Usar HTML/CSS conhecidos; Tailwind opcional, não pré-requisito. Não entregar código pronto pelo mentor; pesquisa direcionada quando houver impedimento.

## 8. Decisões pendentes e riscos
- Confirmar semântica de área, cardinalidades, recorrência, divisão de tarefas, intervalos, fuso horário, feedback tardio, estado agregado e ocorrências excedentes.
- Definir fórmulas, denominadores, dados ausentes, polaridade e pesos futuros; distinguir prazo original e vigente; tratar incerteza das projeções.
- Determinar regras de conflito, desempate, autorização para plano inviável e efeito de prorrogação; preservar registros sem penalizar indiscriminadamente cancelamento.
- Selecionar stack após protótipo; candidata HTML/CSS/JS e Python/API REST/PostgreSQL. Definir migração, modelo de ameaças, retenção, exclusão, RPO/RTO e limites de operação.
- Escopo avançado aumenta risco de atraso e sobreengenharia; validar incrementos internos e limitar trabalho em andamento. Não usar o protótipo local para dados sensíveis reais sem proteções adequadas.
- Pesquisa competitiva anterior não demonstra exclusividade ou superioridade; validar com tarefas comparáveis e uso próprio.

## 9. Controle de mudanças
Baseline: Q01-C; Q02-D (B→D); Q03-B; Q04-D (C→D); Q05-D; Q06-C; Q07-C; Q08-C; Q09-C; Q10-D; Q11-C; Q12-C; Q13-D; Q14-D; Q15-D; Q16-D; Q17-D; Q18-D; Q19-D; Q20-D; Q21-D; Q22-D. As propostas de implementação incremental permanecem refináveis, exceto a inclusão explícita de agendamento automático, versionamento e simulação temporal no MVP avançado. Alterações de escopo exigem decisão do Product Owner e atualização desta baseline. Critérios técnicos pendentes devem ser resolvidos no refinamento da história afetada, não em novo questionário geral.
