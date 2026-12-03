# Wealth Planner Skill v5.2.0 — relatório de aceitação e de diferenças em relação à **arquitetura original v0.4**

> Base da arquitetura: `docs/BASELINE_ORIGINAL_v0.4.md`, SHA256 `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`, texto original sem alterações.  
> Versão anterior: v5.1.0 Skill-First; esta entrega: v5.2.0 Persistent Financial Memory (memória financeira persistente).  
> Posicionamento do projeto inalterado: **Skill profissional, em que o Agente hospedeiro do Codex/Claude Code cuida do raciocínio, da pesquisa e das chamadas de ferramentas**; esta versão acrescenta apenas uma ferramenta local opcional de estado criptografado, não um novo Agente, serviço ou agendador em segundo plano.  
> Maturidade atual: **Developer Preview**. Os testes abaixo são offline; o E2E real com Codex/Claude Code = **NOT_TESTED**.

## A. Escopo desta versão e matriz de alterações (em relação à arquitetura original)

| Restrição/objetivo da arquitetura original | Estado na v5.1 | Evidência na v5.2 | Conclusão da comparação e lacunas remanescentes |
|---|---|---|---|
| **Skill-First**: o Agente hospedeiro chama as ferramentas, e a Skill orienta | Sim; a memória existia apenas nas normas | `SKILL.md` acrescenta o roteamento da memória e os requisitos de autorização; `workflows/local-memory.md`; `scripts/memory_cli.py` opcional | **Conforme**; nenhum novo Agente foi criado. A autorização humana real ainda depende de o host obtê-la corretamente, o que não foi validado de ponta a ponta |
| **D01 Perfil pessoal e fontes dos fatos** | Simplificado; JSON ou entrada única | `lib/wealth_core/local_memory.py`: fatos tipados, com data e fonte; `read` marca registros vencidos e datas futuras | **Reforçado, mas PARCIAL**; sem verificação em contas, e os dados informados pelo usuário e guardados não são fatos verificados |
| **D03 Fluxo de caixa** | Cálculo e planejamento | Memória opcional: `income.monthly_*`, `expenses.*`, `assets.*`; instantâneos mensais mantêm a moeda original | **Reforçado, mas PARCIAL**; não há conciliação real de extratos nem leitura automática dos saldos de ativos |
| **D09 Decisão e aprovação** | Regras da Skill e normas de chamada de ferramentas | Aprovação do usuário antes de gravar, com `preview`/`update`; `change_sha256` + `expected_revision` | **Reforçado, mas PARCIAL**; o digest não autentica a identidade nem a autorização do usuário; a aprovação real no host precisa ser verificada separadamente |
| **D10 Auditoria e gestão dinâmica** | Comparação de relatórios, sem armazenamento persistente | Cofre AES-GCM, registro de alterações, instantâneos de versão, `compare`, forget/purge/delete/export | **Principal implementação desta versão**; sem monitoramento autorizado em segundo plano, sem gestão formal de chaves, sem auditoria independente de ACL do Windows, sem apagamento de backups |
| Banco de dados/cache privado do usuário **opcional** | Sem armazenamento persistente | Duas raízes privadas do sistema operacional (cifra e chave separadas); não é inicializado por padrão | **Conforme**; sem sincronização na nuvem; não se guardam dados do usuário na pasta de instalação da Skill nem no Git |
| Níveis de permissão L0/L1/L2/L3 | Regras orientativas | L1 leitura, L2 gravação/exclusão item a item, sem L3; uma CLI que declara ter autorização cabe ao host verificar | **Conforme ao desenho**; a flag estática `--consent` por si só não garante a autorização humana |
| Manutenção dos dez domínios profissionais e dos doze estados de trabalho | 10/12 | Índice e linha de base originais inalterados; a memória é roteada por `INTAKE` / `FACT_VERIFICATION` / `EXPLAIN_AND_MONITOR` | **Todos mantidos**; nenhuma capacidade profissional antiga foi removida nem o fluxo original alterado |
| Código necessário reprodutível, sem construir um Agente genérico | Backend aritmético opcional mantido | Pequeno adaptador local de arquivos criptografados; sem inferência, sem coleta na web, sem laço de agendamento | **Conforme**; introduz a dependência opcional `cryptography`; sem a dependência, recusa-se gravar em texto simples |

### Capacidades centrais e limitações da v5.2

**Comportamentos locais implementados:** quando o usuário consente expressamente, inicializa-se um armazenamento privado independente; o usuário aprova a leitura; só se guardam fatos datados dentro de uma lista de permissões, planos ou decisões curtos e suas revisões; o armazenamento é um cofre local criptografado; um segundo processo carrega o mesmo cofre e compara as mudanças; é possível revogar o uso, esquecer campos, limpar categorias, excluir completamente o cofre local e, com o risco aceito explicitamente pelo usuário, exportar em JSON; conflitos de versão são recusados sem sobrescrita silenciosa; caminhos dentro do Git, links simbólicos, permissões e chave ausente são recusados. O `SKILL.md` orienta o host a escolher as ferramentas disponíveis, e não a simular por conta própria as chamadas de ferramentas do Codex/Claude Code.

**Explicitamente não implementado:** sincronização automática de contas reais do cliente, memória sincronizada entre dispositivos ou na nuvem, armazenamento de chaves em hardware do sistema operacional, auditoria independente de ACL do Windows, recuperação de chaves e backup criptografado, revisão periódica automática, fluxo completo de autorização e carregamento em clientes reais de host, e garantia de exclusão total de conversas de outras IAs, backups antigos ou arquivos exportados.

## B. Comparação dos dez domínios profissionais originais (D01–D10)

Legenda de estado: `PARTIAL` significa que existe parte do código ou das normas, mas ainda não se alcançou a capacidade fim a fim do objetivo original; a existência de um arquivo não equivale a uma capacidade implementada.

| ID | Responsabilidade original | Evidência da v5.2 / o que foi mantido | Estado | O que ainda falta, riscos ou próximo passo |
|---|---|---|---|---|
| **D01** | Perfil e qualidade dos dados | `schemas/profile-v5.schema.json`, `lib/wealth_core/profile.py`, **novo `local_memory.py` com fatos datados e de fonte conhecida** | **PARCIAL (reforçado)** | Conciliação real de extratos, fusão de contas duplicadas, verificação de conflitos entre múltiplas fontes de dados |
| **D02** | Região e conformidade jurídica | `workflows/jurisdiction-tax.md`, `jurisdictions/`, `jurisdiction_v5.py` | **PARCIAL (mantido)** | Aplicação vigente de impostos locais; revisão profissional e cálculo preciso por ano fiscal; afirmações históricas de residência fiscal são apenas declarações de fato |
| **D03** | Fluxo de caixa, dívidas e liquidez da família | `finance.py`, `household.py`, **`local_memory.py`, instantâneos financeiros** | **PARCIAL (reforçado)** | Conciliação de fluxos de várias contas, modelos de previdência social/aposentadoria e de contratos de dívida |
| **D04** | Ciclo de vida e metas de 10 a 30 anos | `workflows/lifecycle-and-safety.md`, `household.py` | **PARCIAL (mantido)** | Casamento, saúde, educação, aposentadoria, herança/trust e dinâmica de fluxos de longo prazo |
| **D05** | Evidência econômica e conflitos entre teorias | `workflows/theory-evidence-and-conflicts.md`, `policies/theory_graph.json` | **PARCIAL (mantido)** | Revisão sistemática de artigos originais, validade externa das conclusões e integração de teorias mais amplas |
| **D06** | Variáveis macro lentas de longo prazo | `references/long-horizon-macro.md`, `macro_review.py` | **PARCIAL (mantido)** | Premissas validadas de RMB/USD de longo prazo e integração real com fontes; é proibido tratar a memória histórica como cotação atual de mercado |
| **D07** | Política de investimento e gestão de carteira | `portfolio.py`, `workflows/portfolio-and-macro.md` | **PARCIAL (mantido)** | Carteiras líquidas de impostos em várias jurisdições, elegibilidade real dos produtos e uma IPS executável |
| **D08** | Simulação matemática e validação de risco | `simulation.py`, `goal_math.py`, `wealth_v5.py` opcional | **PARCIAL (mantido)** | Calibração com parâmetros reais de mercado e de caudas extremas; validação fora da amostra |
| **D09** | Restrições rígidas, candidatos e aprovação de execução | `policies/core-decision.md`; **novos** `preview` e barreira de gravação por digest + CAS | **PARCIAL (reforçado)** | E2E confiável da aprovação real do usuário no host e das chamadas de pesquisa externa |
| **D10** | Auditoria, monitoramento dinâmico e correção de erros | `workflows/dynamic-review-protocol.md`, **`workflows/local-memory.md`, `local_memory.py`** | **PARCIAL (principal capacidade implementada)** | Armazenamento persistente condicional já utilizável; sem agendamento autorizado de longo prazo nem conector privado; recuperação de desastres e de chaves não estão em produção |

**Contagem quantitativa:** D01–D10: 10/10 mantidos; 10/10 com implementação parcial; nenhum domínio declarado concluído. A v5.2 reforça apenas as subcapacidades indicadas de D01/D03/D09/D10; não se deve inferir que os outros seis domínios subiram de maturidade automaticamente.

## C. Os doze estados originais, sem alteração de definição

| Estado | Responsável principal | Alteração/verificação na v5.2 | Lacuna ou rebaixamento |
|---|---|---|---|
| `INTAKE` | Host | Identifica se o usuário pediu explicitamente para lembrar; memória **desligada** por padrão | Sem autorização, a pergunta segue como Skill sem estado |
| `CAPABILITY_CHECK` | Host | Verifica se o host pode acessar Python local, armazenamento e dependências | Sem arquivos, dependências ou permissão, volta-se ao modo sem estado |
| `FACT_VERIFICATION` | Host + regras de verificação | Guarda data e fonte; marca como `stale`/`future` | Ler um fato antigo não significa que a conta foi verificada |
| `JURISDICTION_GATE` | Host usando fontes oficiais | Informações antigas de jurisdição precisam de nova verificação de vigência | Sem verificação: `NOT_VERIFIED` |
| `HOUSEHOLD_SOLVENCY` | Host + matemática | Lê resumos históricos com autorização | Caixa e passivos ainda precisam de nova conferência com evidências |
| `GOAL_AND_LIFECYCLE` | Host | Pode guardar datas e intervalos de metas | Mudanças grandes nas metas de vida disparam um novo planejamento |
| `EVIDENCE_RESEARCH` | Host | Pode guardar IDs curtos de evidência; um arquivo não é a legislação mais recente | Fontes importantes exigem nova consulta aos documentos oficiais |
| `MACRO_SCENARIOS` | Host + matemática | Premissas macro antigas não podem ser tratadas como cotações novas | Não se reconfigura a estratégia automaticamente a partir das notícias do mês |
| `CANDIDATE_PLANS` | Host | Pode guardar resumos curtos de planos com premissas e estado | Rascunhos não podem se passar por planos confirmados pelo usuário |
| `DETERMINISTIC_AND_STOCHASTIC_VALIDATION` | Host + matemática opcional | Simulação e cálculo continuam disponíveis sob demanda | Resultados de Monte Carlo não calibrados não são probabilidades objetivas |
| `POLICY_CHECK` | Host | Acrescenta autorização de gravação, arquivos isolados e lista de permissões de dados seguros | A autorização do usuário não pode ser substituída por uma flag `--consent` |
| `EXPLAIN_AND_MONITOR` | Host | Pode executar comparações antigo/novo sob demanda, auditar o histórico, limpar e excluir | Não há monitoramento autônomo em segundo plano nem monitoramento periódico autorizado |

**Conferência dos estados: 12/12 nomes, ordem e definições mantidos**; nenhum desvio em relação à máquina de estados da linha de base v0.4.

## D. Segurança, privacidade e limites de execução

| Restrição original | Execução na v5.2 | Riscos remanescentes |
|---|---|---|
| L1 de leitura privada, L2 de gravação, L3 sem transações automáticas | `SKILL.md`, `workflows/local-memory.md`, `memory_cli.py` | Flags da CLI e digests de validação não comprovam que um humano aprovou; depende do fluxo real de autorização do host |
| Armazenamento local/privado opcional, sem subir para o Git | `default_data_root`, `default_key_root`, `_is_repo_path`, `.gitignore` | Um diretório privado fora do Git pode ser lido por processos do mesmo usuário do sistema; sandboxes na nuvem não compartilham a memória local |
| Não confundir recebimento real com lucro simulado da PF | `ALLOWED_FACTS` permite apenas `income.monthly_pf_bank_received` | A veracidade dos recebimentos depende do usuário ou de conector autorizado; o registro guardado não é prova |
| Isolamento de múltiplas moedas e registro de metadados | `_fact_valid` exige moeda ISO, `as_of` e fonte para valores monetários | Não há conversão cambial automática nem patrimônio líquido total entre moedas |
| Evitar dados legais ou de mercado desatualizados | `read` marca registros vencidos/futuros; regras de fonte oficial no `SKILL.md` | Leis e impostos atuais continuam dependendo de consulta pelo host, com auditoria de versão |
| Exclusão pelo usuário | `forget_field`, `purge`, `delete`; limpa textos livres derivados | Não é possível apagar backups anteriores, conversas antigas ou exportações; arquivos de bloqueio de caminho podem permanecer |
| Proibição de iniciar Agente ou processo em segundo plano por conta própria | `memory_cli.py` opera somente por linha de comando | O E2E real no host ainda não foi validado e permanece marcado como NOT_TESTED |

**Mecanismos de persistência segura:** AES-256-GCM, arquivo de chave independente, permissões privadas em POSIX, substituição atômica, bloqueios e controle de versões; sem biblioteca de criptografia, recusa-se o fallback para texto simples. ACL do Windows e Keychain não foram auditados formalmente. Detalhes em `docs/LOCAL_MEMORY_SECURITY_v5.2.md`.

## E. Registros de testes e demonstrações (local, 2026-10-11)

| Item verificado | Comando ou evidência | Resultado |
|---|---|---|
| Preservação do SHA da linha de base original | `sha256sum docs/BASELINE_ORIGINAL_v0.4.md` | **PASS** — SHA indicado acima |
| Integridade estrutural | `python tools/check_architecture.py --strict` | **PASS**: 10/10 domínios profissionais, 12/12 estados, hash da base v0.4 conferido |
| Regressão do código histórico | `python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q` | **PASS**: 46 itens históricos |
| v5 + arquitetura + regressão da memória | `python -m unittest discover -s tests -p 'test_*.py' -q` | **PASS**: 138 itens (incluindo 29 testes de memória e os novos testes de regressão arquitetural; total 46+138=184 itens) |
| Teste aritmético de fumaça das quatro cidades e do PF transfronteiriço | `python scripts/wealth_v5.py run --input ...` | **PASS**: Shenzhen, Xangai, Nova York, Chicago e PF transfronteiriço — 5 casos fictícios; apenas aritmética/estrutura |
| Reprodução com vários processos da memória | `docs/MEMORY_OFFLINE_DEMO_v5.2.md` | **PASS**: salário fictício de 20 mil → 30 mil, leitura em dois processos, comparação de versões e exclusão |
| Esquema JSON e validação do código | `schemas/memory-changes-v5.2.schema.json`, `validate_changes` | **PASS**: autoteste do esquema JSON, exemplos válidos e validação no código |
| Pacote portátil e independente da Skill em ZIP | Descompactado em diretório temporário, executando apenas a partir do caminho da Skill `status/init/preview/update/read/delete` | **PASS**: sem precisar da raiz do repositório; leitura e gravação criptografadas do cofre fictício e exclusão aprovadas |
| Integração real com Codex/Claude Code | `tests/host_e2e/ACCEPTANCE_MEMORY_v5.2.md` | **NOT_TESTED**; não pode ser apresentada como bem-sucedida |

## F. Desvios auditados e riscos remanescentes (nada pode ficar oculto por causa de novas funcionalidades)

- **A nova ferramenta Python local desvia do modelo Skill-First?** Não. O programa de armazenamento apenas oferece entrada e saída seguras e opcionais; não executa inferência de LLM, pesquisa na internet, tarefas agendadas nem operações financeiras. O host pode simplesmente não instalá-lo. Ela se encaixa no item original "DB/cache/estado privado opcional".
- **Custo de desempenho e portabilidade:** ativar a memória exige Python e a dependência opcional de criptografia; hosts totalmente isolados na nuvem não acessam arquivos locais por padrão; o caminho sem memória continua a concluir a análise original normalmente.
- **Limites de armazenamento:** o texto cifrado AES e a chave legível pelo mesmo usuário do sistema oferecem apenas proteção local, sem módulo de segurança de hardware; não é possível garantir segurança se o dispositivo estiver comprometido; a exportação de arquivos e o histórico de conversas do host podem vazar dados pessoais.
- **Riscos regulatórios e de confiabilidade financeira:** as lacunas originais em retornos de longo prazo e em impostos globais continuam existindo; a memória não aumenta a correção da própria pesquisa.
- **Linha de base arquitetural única:** o texto original v0.4 e o seu SHA não podem ser alterados silenciosamente; qualquer funcionalidade nova deve continuar respeitando os 10 domínios, os 12 estados e as fronteiras de aprovação L0–L3.

## G. Próximas tarefas prioritárias (limitadas a evidências e necessidades)

1. Executar `ACCEPTANCE_MEMORY_v5.2.md` em Codex e Claude Code **reais e locais**, guardando os registros de chamadas de ferramentas e de autorização já anonimizados (não é possível usar uma CLI simulada para isso).
2. Verificar de forma independente, em Windows/macOS, as ACLs de armazenamento, os sistemas de chaves, o acesso concorrente e a segurança entre sessões; se necessário, migrar para o keyring do sistema operacional ou para a gestão privada criptografada suportada pelo host.
3. Acrescentar prazo de retenção configurável pelo usuário, migração/backup/restauração seguros e sincronização criptografada entre ambientes (desligada por padrão, com autorização independente para cada item).
4. Dar continuidade a tributação, modelos de investimento de longo prazo e calibração probabilística conforme os domínios originais; esta versão não pulou nenhum dos compromissos originais que ainda faltam.

**Conclusão da liberação: os testes estruturais, unitários, dos cinco cenários e de empacotamento independente da Skill passaram offline; pode-se entregar como "Developer Preview + verificação offline aprovada da memória local, com host real não testado". Não se deve chamar isso de cofre de produção nem de consultor financeiro autônomo.**
