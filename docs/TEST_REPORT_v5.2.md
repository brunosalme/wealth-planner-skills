# Wealth Planner Skill v5.2.0 — desenvolvimento offline, testes e relatório de diferenças

**Data:** 2026-10-11  
**Objeto da verificação arquitetural:** o documento original *Visão geral da arquitetura e lacunas de capacidade v0.4* (SHA256 travado `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`)  
**Versões:** v5.1 → v5.2.0  
**Maturidade:** Developer Preview; ponta a ponta real no host: **NOT_TESTED**.

## O que foi concluído nesta versão

- O `SKILL.md` passa a registrar como invariantes que **o Agente hospedeiro executa** e que **a Skill define as regras**; inclui as entradas opcionais de memória local (ativação voluntária, leitura, gravação e revisão). Não foi criado nenhum agendador novo de LLM/Agente.
- `local_memory.py` (ferramenta opcional) implementa um cofre privado AES-256-GCM, arquivo de chave independente, campos, fontes e datas em lista de permissões, marcação de dados obsoletos e com data futura, pré-visualização exata das alterações, conferência do resumo de aprovação, controle de versão por CAS, histórico de snapshots, resumos de planos e decisões, comparação, esquecimento de campos, limpeza por categoria, exclusão completa do cofre e da chave locais, e exportação em texto claro com cautela.
- `memory_cli.py` usa linha de comando dirigida pelo host; a autorização passa pelos processos L1/L2 — os parâmetros `--consent-*` **não são uma autenticação real do usuário**. Toda atualização exige ao mesmo tempo a **impressão digital da pré-visualização** e a **revisão esperada**; se algum deles não bater, a gravação é recusada.
- O armazenamento fica fora do diretório de instalação e do repositório Git, e por padrão não há memória ativa; a ativação depende de `cryptography>=42,<49`; se a biblioteca de criptografia faltar, o sistema gera erro e não salva texto claro.
- Republicação das especificações, do JSON Schema, dos casos fictícios entre sessões, dos testes unitários, de permissão e de privacidade, e da lista manual de aceitação do host; os fundamentos originais de finanças e de direito tributário foram mantidos.

## Resultados reais de execução

| Tipo | Forma de execução | Resultado | Significado / limitação |
|---|---|---|---|
| Verificação estrutural da arquitetura original v0.4 | `python tools/check_architecture.py --strict` | **PASS**; 10/10 domínios, 12/12 estados, hash do texto original idêntico | Verificação estática de estrutura, não avalia a conclusão financeira |
| Regressão histórica de unidade | `python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q` | **46 PASS** | Regressão com premissas sintéticas dos cálculos originais e da pré-checagem regulatória |
| Regressão do repositório (com memória) | `python -m unittest discover -s tests -p 'test_*.py' -q` | **138 PASS** | Inclui 29 testes independentes da memória e casos negativos da guarda arquitetural |
| **Total** | Duas suítes acima | **184/184 PASS** | Não executado em dispositivo de usuário real |
| Teste de fumaça dos 5 casos financeiros | Shenzhen, Xangai, Nova York, Chicago, PF transfronteiriça (JSON) | **5/5 PASS** | Apenas capacidade de execução offline com entradas do usuário e cenários matemáticos; não representa verificação das leis tributárias mais recentes |
| JSON Schema | Verificação de estrutura Draft 2020-12 + validação de exemplo fictício | **PASS** | Não substitui a validação semântica de lista de permissões em Python |
| Compilação do código Python | `python -m compileall ...` | **PASS** | Verificação de sintaxe |
| Cenário de memória em dois processos | `docs/MEMORY_OFFLINE_DEMO_v5.2.md` | **PASS** | Restauração de estado com renda fictícia de 20.000 → 30.000, diferenças e exclusão |
| Portabilidade do ZIP | Descompactar a Skill independente e chamar o CLI de outro caminho | **PASS** | Comprova que não é preciso a raiz do projeto nem outro Agente; não prova o comportamento real do Codex/Claude |
| Pacote completo do código-fonte do GitHub | Descompactar e executar `check_architecture.py --strict` isoladamente | **PASS** | Sem envio ao GitHub; apenas descompactação simulada |
| Carregamento real da Skill no Codex / ferramentas externas | Lista manual de aceitação em máquina/host real | **NOT_TESTED** | Aguarda validação em ambiente real do usuário |
| Leitura entre sessões no Claude Code real | Lista manual de aceitação em máquina/host real | **NOT_TESTED** | Aguarda validação em ambiente real do usuário |
| Sistema de ACL de arquivos Windows/macOS | Teste específico do sistema | **NOT_TESTED** | Não se afirma segurança de armazenamento em nível de produção |

## Resumo de segurança e de diferenças (a arquitetura original prevalece)

**Mantido e em conformidade:** os dez módulos profissionais, os doze fluxos de trabalho, a separação de responsabilidades entre host e Skill, as permissões L0 a L3, a não combinação silenciosa de moedas, o saldo simulado da PF não sendo ativo pessoal, a prioridade para fontes oficiais de vigência de leis, o planejamento macro de baixa frequência, e a regra de não declarar impostos, negociar ou transferir recursos de forma autônoma.

**Acrescentado nesta versão:** a implementação mínima local do "banco de dados privado ou cache seguro autorizado pelo usuário" previsto na arquitetura original. A memória guarda data e fonte, não se converte automaticamente em registro bancário real; toda gravação exige permissão para uma pré-visualização específica, e a retirada, a exportação e a exclusão podem ser feitas.

**Ainda faltando ou com risco:** o host não consegue, por meio do CLI local, autenticar de fato a permissão do usuário (isso exige conversa real e confirmação de permissão); não há sincronização em nuvem entre dispositivos, conexão de contas, aprovação automática de questões tributárias, OS Keychain, auditoria formal de ACL entre sistemas, nem monitoramento em segundo plano; cópias de segurança antigas, exportações e históricos de conversa com IA não podem ser apagados por esta ferramenta após a saída; previsões de mercado ainda carecem de calibração com dados reais. Não se pode afirmar que o planejamento tributário global esteja totalmente implementado.

**Comparação item a item com a linha de base:** [`ARCHITECTURE_ALIGNMENT_v5.2.0.md`](ARCHITECTURE_ALIGNMENT_v5.2.0.md).

## Condições que bloqueiam a publicação

Não se pode apresentar `NOT_TESTED` como aprovado; não se pode criar nem gravar memória privada sem autorização do usuário; não se pode guardar memória em diretório Git público; e não se pode dar como comprovada a conformidade jurídica e tributária nem a segurança de fundos com base apenas nesses testes offline. A próxima etapa prioritária é executar testes de permissão e de segunda sessão nos ambientes reais instalados do Codex e do Claude Code, e concluir a auditoria de segurança de armazenamento em Windows/macOS.
