# Wealth Planner Skill v5.5.0 — comparação item a item com a arquitetura original v0.4

**Especificação original:** `docs/BASELINE_ORIGINAL_v0.4.md`; SHA256 travado `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`, sem alterações.  
**Origem do desenvolvimento:** `main` do GitHub `bojing951-hash/wealth-planner-skills` no início do desenvolvimento (commit `ae0f043f0e19ef49c8915fd2a53e324d10561245`, v5.4.0). A v5.5.0 é um artefato de desenvolvimento independente, **não enviado diretamente ao repositório do usuário**.  
**Limites do produto:** Skill-First / Developer Preview; o host Codex ou Claude Code cuida da pesquisa autônoma, das chamadas reais de ferramentas, da aprovação e do relatório. O novo programa Python faz apenas a conferência contábil opcional e a validação de completude da saída; não oferece Agente independente, conector bancário nem negociação automática.

## 1. Os dez módulos profissionais: objetivo original → evidência desta versão → o que ainda falta

| Domínio | Exigência original v0.4 | Conteúdo concreto adicionado/mantido nesta versão | Estado de conclusão | Pendências e riscos |
|---|---|---|---|---|
| D01 Perfil financeiro e qualidade dos dados | Fontes de renda, titularidade, autenticidade dos ativos, datas, evidências | `workflows/high-income-crossborder-trader.md` define a conferência dos três registros: recebimento bancário, PF e corretora própria; `references/wealth-ownership-ledger.md`; casos sintéticos e testes negativos | PARCIAL, bastante reforçado | Não há verificação independente de extratos bancários/da corretora, nem de beneficiário efetivo real, nem tabela completa de ativos |
| D02 Jurisdição e conformidade | Região, residência fiscal, natureza da renda e normas vigentes | Prioriza a distinção entre três pontos de conexão: moradia em Shenzhen, recebimento em Hong Kong e pagamento no exterior; proíbe alíquotas sem base; permite bloqueio tributário com planejamento não tributário em paralelo | PARCIAL, fluxo de trabalho reforçado | Não consulta automaticamente a legislação vigente nem produz conclusões bilaterais tributárias confirmadas |
| D03 Fluxo de caixa e dívidas | Renda real, despesas fixas, obrigações, impostos, capital operacional | `trader_wealth_reconcile.py` separa recebimentos externos de transferências internas da corretora; o financiamento de veículo é tratado como pagamento em caixa, e não como consumo integral; a despesa de lazer anterior não desaparece silenciosamente | PARCIAL, aritmética reforçada | Sem conciliação automática de extratos autorizados, sem separação de principal e juros do financiamento, sem valor real mensal de impostos |
| D04 Ciclo de vida e metas | Responsabilidades familiares, compra de imóvel, aposentadoria, seguros, herança e prazos | O fluxo de trabalho geral do ciclo de vida é mantido; no ramo de alta renda, quando o prazo e a base patrimonial são desconhecidos, só se dão estruturas condicionais, sem estimar uma data de independência financeira | PARCIAL, sem ampliar a escolha de investimentos | Não foram entregues os cálculos completos de previdência, seguros, saúde, trust e sucessão |
| D05 Economia baseada em evidências e teorias | Decisão por evidência de pesquisa original/teórica | Mantém `theory-evidence-and-conflicts.md` e o grafo de relações teóricas; esta versão destaca que a identidade contábil vem antes de opiniões não verificadas | PARCIAL, mantido | Não há avaliação sistemática independente da literatura original |
| D06 Macro de longo prazo | Juro real, inflação, avaliações, validade dos cenários | Mantém a pesquisa de variáveis lentas, sem recomendação de negociação com base em notícias de curto prazo; quando a continuidade da renda não está comprovada, não se extrapola a renda para 20 anos | PARCIAL, mantido | Distribuições de retorno de ativos e premissas macro em RMB/USD não calibradas |
| D07 Política de investimento | Diversificação, custos, risco, conformidade, objetivos pessoais | Conforme a decisão anterior do usuário, esta versão apenas cria a separação de recursos e os limites de decisão, sem ampliar a recomendação de produtos específicos | PARCIAL, adiado de propósito | Produtos investíveis concretos, carteira líquida após impostos e IPS continuam imaturos |
| D08 Matemática e risco | Modelos reproduzíveis, choques simultâneos, testes de fluxo de caixa | `trader_wealth_reconcile.py` opcional; dois cenários de reserva de caixa; exigência de teste conjunto de interrupção de renda e queda da corretora | PARCIAL, reforçado | Sem distribuição real de risco de cauda nem calibração conjunta de probabilidades |
| D09 Decisão e execução | Comparar várias alternativas dentro de restrições, com execução observável | Três caminhos: defensivo, equilibrado e capital operacional de negócio; cascata de recursos; ações de 30/90/365 dias; `trader_plan_quality.py` verifica a conciliação de valor e de recursos do usuário | PARCIAL, reforçado | Não é possível comprovar que o host real segue essas regras; não substitui um consultor habilitado |
| D10 Auditoria, memória e revisão | Fontes de dados, estado anterior, aprovações e histórico de mudanças | Exige registro do Skill efetivamente carregado com versão; registra separadamente caixa, valor líquido de ações, status tributário e escopo de despesas; a memória continua desligada por padrão | PARCIAL, reforçado | Faltam aprovação real entre múltiplos hosts e sessões, sistema de chaves auditado e monitoramento dinâmico em segundo plano |

**Resultado item a item: D01–D10 mantidos (10/10); todos os domínios continuam `PARCIAL`, sem declarar `CONCLUÍDO` por causa desta atualização.**

## 2. Doze estados: estado original → responsabilidade na v5.5 e diferenças

| Estado original | Responsabilidade de execução e o que foi implementado | Política de falha/degradação |
|---|---|---|
| `INTAKE` | O HOST identifica PF + negociação em corretora própria + recebimento em Hong Kong e inicia o ramo específico; separa fatos conhecidos de registros antigos | Entradas faltantes geram apenas recomendações condicionais |
| `CAPABILITY_CHECK` | O HOST confere a busca real disponível, os arquivos, a aritmética, as permissões de memória e a versão da Skill instalada | Não finge ter acessado contas ou leis |
| `FACT_VERIFICATION` | O HOST distingue recebimento externo, saldo simulado da PF, lucro mensal da corretora, patrimônio líquido da corretora e transferências bancárias internas; conferência determinística opcional | Patrimônio líquido não determinado é marcado como UNKNOWN |
| `JURISDICTION_GATE` | O HOST distingue residência de fato, residência fiscal, pagador/titular da operação e o endereço de recebimento em Hong Kong; verifica a vigência das leis | Sem verificação, não se dá conclusão jurídica definitiva nem se calcula a carga tributária real |
| `HOUSEHOLD_SOLVENCY` | O HOST separa despesas de vida/financiamento de veículo/despesas de negócio, caixa de emergência e impostos a pagar; dois cenários de consumo | Meta de reserva não significa reserva formada; imposto desconhecido não é zero |
| `GOAL_AND_LIFECYCLE` | O HOST associa capital operacional, preservação da vida, ativos de longo prazo e recursos de metas de curto prazo, por finalidade | Não se inventam datas de aposentadoria quando idade e metas são desconhecidas |
| `EVIDENCE_RESEARCH` | O HOST busca fontes reais aplicáveis, usando lógica contábil/financeira e níveis de qualidade das fontes | Fonte indisponível: `NOT_VERIFIED` |
| `MACRO_SCENARIOS` | O HOST estuda variáveis lentas quando a meta é de 10–20 anos; se a meta não estiver definida, pode adiar | Não trata variações de mercado de curto prazo como instrução |
| `CANDIDATE_PLANS` | O HOST oferece pelo menos dois caminhos condicionais viáveis: defensivo, alocação de capital de longo prazo e trade-off de continuidade do negócio | Sem condições suficientes, não se emite percentual arbitrário |
| `DETERMINISTIC_AND_STOCHASTIC_VALIDATION` | O HOST usa suas próprias ferramentas de código ou o programa opcional de conferência; teste de estresse conjunto de interrupção de renda e perda de títulos | Sem calibração do modelo, não se dá probabilidade de sucesso |
| `POLICY_CHECK` | O HOST aplica os portões rígidos de lei, liquidez, titularidade de ativos, dupla contagem, confidencialidade e autorização do usuário | Sem autorização, não há operação em conta nem gravação em memória privada |
| `EXPLAIN_AND_MONITOR` | O HOST entrega uma estrutura de gestão de recursos útil ao indivíduo, com ações, fontes, questões em aberto e métricas de revisão | Sem agendador, não se declara monitoramento em tempo real |

**Resultado dos estados: 12/12 nomes e ordem mantidos; nenhum 13.º estado introduzido.**

## 3. Papéis-chave e auditoria de segurança

- **O host é o executor:** realiza a investigação, a revisão da literatura, a obtenção de dados da rede e de arquivos, o julgamento profissional, executa os programas opcionais e produz o relatório.
- **A Skill é a norma profissional:** define a classificação dos problemas, a conferência dos três registros, as evidências, os riscos, a estrutura de políticas por camadas, a ordem do relatório e os portões de qualidade.
- **O código opcional faz a conferência contábil:** `trader_wealth_reconcile.py` marca a diferença entre declarações do usuário e comprovação por extrato; não consegue determinar a identidade fiscal real, a autenticidade dos recebimentos bancários nem a adequação de investimentos.
- **Limites mantidos:** L0 (informação pública, de acordo com as permissões do host); L1 (registros pessoais, mediante autorização); L2 (gravação na memória privada, aprovada caso a caso); L3 (transferências, abertura de contas, declarações fiscais e negociações autônomas continuam proibidas); nenhum dado privado vai para o repositório Git.
- **PF versus corretora:** o valor nominal simulado de uma conta PF que não pertence ao usuário não é patrimônio pessoal; o patrimônio líquido de uma corretora em que o usuário tem titularidade efetiva pode ser patrimônio, mas é preciso identificar alavancagem, restrições e avaliação. Transferências internas da corretora não podem ser contadas de novo como nova riqueza.
- **Continente/Hong Kong/dólar:** Hong Kong é apenas o local de recebimento; residência fiscal, classificação da renda, câmbio e canais de investimento devem ser verificados separadamente, sem presumir conclusões tributárias automáticas.

## 4. Diferenças em relação à v5.4 e auditoria de desvios

**Acrescentado:** ramo específico de consultoria transfronteiriça de alta renda com várias contas; tabela de verificação da titularidade dos ativos; intervalos hipotéticos de custos e despesas; estresse simultâneo; camadas de recursos/cascata de recursos; programa contábil opcional e puro; verificador opcional de qualidade do relatório; exemplos sintéticos positivos e negativos.

**Mantido:** consultoria profissional da v5.3; valor e atribuição comportamental da v5.4; memória criptografada da v5.2 e a arquitetura original v0.4. A pedido do usuário, a alocação complexa de investimentos fica para depois; nenhuma regra de temporização de ativos foi acrescentada.

**Nenhum desvio estrutural encontrado, mas há riscos de entrega não resolvidos:** a conferência de dados é apenas matemática, não jurídica; uma verificação estrutural do relatório pode ser satisfeita por texto de modelo e não comprova o valor real da recomendação; não há comparação cega com o host real; não se deve assumir como fato uma tributação incerta de 35–45%; há risco de que o host carregue por engano uma versão antiga da Skill instalada na conta principal.

## 5. Testes, aceitação e trabalho restante

- Verificação estática da arquitetura e testes de regressão: ver `docs/TEST_REPORT_v5.5.md`, que registra os resultados **após a execução**. Sem execução local, nada pode ser marcado como PASS.
- Cenário principal: usuário sintético com PF que informa recebimentos já creditados, faixa de lucro da corretora pessoal, possível despesa antiga de lazer que continua, financiamento de veículo, com impostos e patrimônio líquido da corretora pendentes de verificação. Esses dados sintéticos não podem ser usados como validação com um usuário real.
- Codex e Claude Code reais, carregamento em novas sessões de branch, consulta às leis oficiais reais, leitura autorizada de dados financeiros e memória entre hosts: **NOT_TESTED**.
- Comparação cega de valor para o usuário, com e sem a Skill: **NOT_RUN**.
- O branch `main` atual do GitHub contém a v5.5? **NÃO — ainda não foi enviado.** Nesta rodada, o aplicativo do GitHub tem apenas permissão de leitura; o usuário precisa concluir a publicação por meio de um host autorizado ou de um Git local.

**Decisão de publicação:** só se pode liberar como `v5.5.0 Developer Preview` se a verificação arquitetural, os testes unitários, os casos sintéticos positivos e negativos, o manifesto e o pacote portátil em ZIP passarem todos. Não é permitido afirmar que o usuário recebeu conselho tributário ou de investimento verificado nem melhora financeira real.
