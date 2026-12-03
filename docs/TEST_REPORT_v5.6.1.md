# v5.6.1 — teste offline executado e registro verdadeiro de conclusão

**Data:** 2026-10-12 (ambiente de teste); **escopo:** patch de integridade da Skill portátil v5.6.1, baseado na main pública do GitHub `f7d64e24c5ef77bc4752e707c12523659a13e811` mais o arquivo local enviado pelo usuário. O README original do arquivo **não é o README atual do produto no GitHub**; por isso a sobreposição preserva e atualiza minimamente o README real do GitHub ao ser aplicada. Não é possível enviar ao GitHub a partir desta conexão, que é somente leitura.

## Categorias de execução

| Categoria | Significado | Situação |
|---|---|---|
| SHA da fonte arquitetural original v0.4 | Sem alteração `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb` | PASS |
| `tools/check_architecture.py --strict` | Dez domínios, doze estados, comparação de release, invariantes Skill-First | PASS (estrutura) |
| Testes legados | `python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q` | PASS |
| Regressão do repositório + novos testes da v5.6.1 | `python -m unittest discover -s tests -p 'test_*.py' -q` | PASS |
| Smoke sintético das quatro cidades + PF transfronteiriça | Exemplos existentes do CLI; sem acesso real a banco ou conta | PASS (sintético offline) |
| Fixtures JSON positivas/negativas do Master Plan v5.6 | Verificações estáticas do CLI, mais novos casos inválidos de enums, conciliação falsa e aprovação falsa na v5.6.1 | PASS (sintético offline) |
| Agregador sintético de pontuação cega | `evaluate_blind.py` lê notas de avaliadores **inventadas** | PASS (somente matemática; não é estudo de resultado) |
| Manifesto de conteúdo SHA256 | Gerar/verificar sobre este arquivo local; o README remoto é diferente | PASS (somente local) |
| Codex real instalado executando a Skill até o relatório entregue ao cliente | Nenhum executável de Codex nem host autenticado nesta build | **NOT_TESTED** |
| Claude Code real instalado executando a Skill | Nenhum executável de Claude Code nem host autenticado | **NOT_TESTED** |
| Teste de resultado controlado, cego, mesmo modelo e mesmas ferramentas, Skill versus IA comum | Não é possível iniciar hosts idênticos, isolados e autenticados com esta build | **NOT_RUN** |
| Revisão independente por planejador financeiro especializado ou assessoria tributária | Nenhum profissional licenciado contratado | **NOT_RUN** |
| Merge de PR no GitHub e CI após o merge da v5.6.1 | Conexão com o GitHub somente leitura (pull=true, push=false) | **NOT_PUBLISHED** |

**Por que um `master_plan_quality.py` aprovado não é garantia financeira:** esse código opcional valida um contrato JSON local e algumas contradições contábeis e de permissão. Ele não comprova de forma independente a completude dos extratos do cliente, a classificação legal da renda, a adequação do produto, a concordância real do usuário, a criação causal de riqueza nem o desempenho de previsões.

## Falhas específicas da v5.6 que foram corrigidas

1. Valores inválidos no enum `net_worth_status` não passam mais despercebidos.
2. `asset_completeness=RECONCILED` é recusado enquanto o valor de NAV próprio da corretora e o saldo do empréstimo do veículo estiverem desconhecidos, mesmo que um texto de `reconciliation_reference` seja fornecido.
3. Saldos numéricos válidos, inventário de contas confirmado pelo usuário e referência explícita agora são exigidos **antes que uma declaração estática de completude possa ser aprovada**; isso, porém, não prova que as informações da conta sejam verdadeiras.
4. O status `USER_APPROVED` é recusado sem `plan_approval_reference`. Esse texto não é concessão de permissão; o host precisa obter a aprovação em uma conversa real.
5. As validações do schema funcionam com a biblioteca padrão do Python (sem exigir `jsonschema` em tempo de execução), cobrindo campos obrigatórios, domínios de enum, strings de valores, datas, tipos aninhados e propriedades extras. Palavras-chave de schema não suportadas acionam diagnósticos com bloqueio por segurança; tipos aninhados inválidos não derrubam mais o validador.

## Kit de execução com host real

`tests/host_e2e/ACCEPTANCE_MASTER_PLAN_v5.6.1.md` define as condições exatas de aceitação real para Codex e Claude Code. `tests/skill_vs_baseline/AB_PROTOCOL_v561.md` define um estudo controlado, com o mesmo modelo, de Skill versus ausência de Skill, com 10 dimensões profissionais de pontuação, erros críticos de segurança e agregação de notas inseridas por humanos; os dados de amostra são **valores fictícios de fixture**. Até que essas execuções reais sejam documentadas de forma independente, não se pode afirmar nenhum ganho de patrimônio ou de qualidade atribuível a esta Skill.

## Fragilidades residuais conhecidas

- Referências estáticas não autenticam a aprovação humana nem valores históricos reais de bancos ou ações. Uma conta real ausente pode continuar desconhecida pelo programa, mesmo que o usuário marque o inventário como "completo".
- Não foi adicionado nenhum cálculo tributário regulado, transferência de fundos, recomendação de valores mobiliários por profissional licenciado nem modelo de retorno de ativos totalmente calibrado. Tributo desconhecido bloqueia valores tributários específicos, mas não o planejamento não tributário como um todo.
- Controle de proteção de ramo `.git`, integração com o host, validação de ACL em macOS/Windows, agendador de tarefas de longa duração e retorno de clientes reais continuam fora do escopo e não foram testados.
- A versão `main` remota continua sendo a v5.6.0 até que o PR autorizado pelo usuário seja aplicado e mesclado; nem a construção do ZIP nem os resultados de testes sintéticos são prova de publicação remota.

**Comandos de liberação repetíveis** e seus resultados devem ser registrados depois de aplicar esta sobreposição no checkout **real** do repositório e fazer o merge:

```bash
python tools/check_architecture.py --strict
python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q
python -m unittest discover -s tests -p 'test_*.py' -q
python tools/manifest.py --write
python tools/manifest.py --verify
```
