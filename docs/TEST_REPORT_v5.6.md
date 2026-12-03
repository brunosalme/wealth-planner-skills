# Wealth Planner Skill v5.6.0 — regressão local, verificação estática e limites de aplicação profissional

**Data:** 2026-10-12  
**Origem:** desenvolvimento local da candidata v5.5 somada às novas funções do Master Plan v5.6; a última versão confirmada na main do GitHub é a v5.4 `ae0f043f...`, **a v5.6 não foi enviada**.  
**Forma de execução:** comandos offline e exemplos financeiros sintéticos em ambiente Python local; não houve chamadas a bancos, sistemas tributários ou clientes de IA remotos reais. Os registros de teste valem somente conforme o resultado final dos terminais.

| Verificação | Resultado real | O que comprova / o que não comprova |
|---|---|---|
| SHA256 da linha de base original v0.4 | **PASS** `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb` | O texto original não foi alterado |
| `python tools/check_architecture.py --strict` | **PASS**, dez domínios 10/10, doze estados 12/12 | Estrutura estática, versão e arquivos; não prova a correção técnica das finanças |
| `python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q` | **46 PASS** | Regressão das regras e cálculos já existentes da Skill |
| `python -m unittest discover -s tests -p 'test_*.py' -q` | **275 PASS** (incluindo 25 novos testes da v5.6) | Limites contábeis e financeiros, esquemas, permissões, código e regressões históricas; não é um teste cego de desempenho do modelo |
| **Total de testes unitários** | **321/321 PASS** | Testes de cálculo e de estrutura aprovados; não significa que legislação tributária global, retornos de investimento ou serviços reais tenham sido certificados |
| Cinco cenários existentes executados offline | **5/5 PASS** | Shenzhen, Xangai, Nova York, Chicago e PF transfronteiriça: entradas sintéticas rodam corretamente no código |
| Dois casos positivos de Master Plan da v5.6 | **2/2 PASS** | Validação de estrutura e de uso de recursos para um caso de salário e outro de negociação transfronteiriça complexa |
| Casos negativos deliberados da v5.6 | **FALHA ESPERADA (recusa correta)** | Alocação duplicada, carga tributária não verificada usada para afirmar valor exato investível, ação marcada como executada sem comprovante e ausência de cenário atual para comparação |
| JSON Schema | **PASS** (jsonschema local Draft 2020-12 e casos positivos) | O contrato formal de máquina é válido; não é certificação jurídica nem de adequação de investimento |
| Verificação de compilação Python | **PASS** | Sem erros de sintaxe |
| `python tools/manifest.py --verify` | **PASS** (verificação local após o empacotamento final; ver registro de build) | Consistência dos arquivos do pacote local; não cobre os hashes de um README remoto diferente |
| Cópia independente da Skill e execução do CLI | **PASS** (somente em diretório temporário isolado local) | Links de recursos e ferramentas Python funcionam fora do repositório; não equivale a carregamento bem-sucedido na interface do host |
| Codex real com acesso à internet e análise financeira de dados | **NOT_TESTED** | Exige instalação real do usuário e permissões de ferramentas |
| Carregamento real do Claude Code, pesquisa e continuidade de memória | **NOT_TESTED** | Não pode ser declarado como feito |
| Teste cego Skill versus IA sem Skill / avaliação profissional | **NOT_RUN** | Ainda não é possível afirmar superioridade significativa sobre a IA comum |

## Os 25 novos testes de regressão e o escopo de prevenção de erros

- Os dois exemplos completos de Master Plan sintéticos precisam passar de forma independente.
- Apenas ativos **de propriedade pessoal** podem ser alocados a finalidades; valores simulados da PF não participam da alocação, e ativos restritos não podem ser usados como liquidez imediata.
- O resultado não realizado da corretora não pode ser tratado como uma conta separada de patrimônio líquido.
- A soma dos valores alocados a finalidades diferentes para um mesmo ativo não pode exceder o valor líquido, e a moeda não pode mudar sem aviso.
- Sem tributos verificados, o sistema recusa indicar um "valor final investível" exato; base de ativos incompleta não pode ser declarada completa.
- O plano precisa incluir o cenário de status quo como contrafactual, cada ação precisa corresponder a uma política válida, uma ação sem comprovante não pode ser marcada como concluída, e um plano completo precisa ter responsabilidades de 30/90/365 dias.
- `autonomous_financial_actions=true` é proibido, e a ferramenta de qualidade não cria arquivos privados de perfil.
- Todos os valores monetários usam strings decimais finitas e não negativas.
- Quando uma meta puramente nominal pode ser atingida com retenção de caixa sob hipótese de retorno de 0%, o modelo deve admitir a recomendação de **não assumir risco de investimento extra apenas para cumprir a meta** (exemplo sintético: após 10 anos, 100.000 + 9.000 × 120 = 1.180.000 yuans, ignorando variações de renda, consumo e inflação).

## Verificação de uso (pendente, com pessoas e host real)

Use `tests/host_e2e/ACCEPTANCE_MASTER_PLAN_v5.6.md` com o mesmo caso de alta renda transfronteiriça e com a carteira de corretora própria, para comparar se a resposta evoluiu da antiga "lista de três riscos" para um **Master Plan** com patrimônio líquido conferível, separação de finalidades, tabela de políticas, responsabilidade clara nas decisões, planos condicionais e registro de progresso real. Também é necessário que a mesma modelo, os mesmos documentos e as mesmas permissões de ferramenta façam um controle cego sem Skill, com avaliação independente; só depois disso é possível afirmar a vantagem do produto.

## Limites conhecidos

- O `master_plan_quality.py` opcional verifica apenas estrutura e contradições contábeis evidentes; um texto formalmente completo, porém de pouco valor, pode passar. É necessária revisão humana e retorno de clientes reais.
- Quando ativos, obrigações tributárias, caixa disponível e titularidade não estão verificados, o sistema não apresenta uma conclusão real do tipo "quanto pode ser investido".
- Não foram implementados: recomendação de investimento por instituição licenciada, parecer tributário ou jurídico, cálculo global exato de tributos, conexão financeira em tempo real, calibração de modelos, teste ponta a ponta no host real, tarefas autorizadas em segundo plano nem operações bancárias ou de corretora.
- Esta versão não garante retorno de investimento e não significa nenhuma parceria com as instituições cujos métodos foram consultados.

**Rótulo de liberação: Developer Preview / candidata local / sem envio ao GitHub / sem teste ponta a ponta no host real.**
