# Wealth Planner Skill 5.7.0 — comparação com a linha de base ORIGINAL v0.4 e auditoria de diferenças

**Esta é uma versão de camada de funcionalidades, não uma nova arquitetura.** Fonte original imutável: `docs/BASELINE_ORIGINAL_v0.4.md`, SHA256 `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`. Baseada no commit `9eb67f9e42b19e0c20187b8ac21582fa9a0b8825` da `main` do GitHub (merge do PR #4, v5.6.1), desenvolvida na branch `feat/four-bucket-v5.7`.

**Contrato preservado:** o Agente HOST executa o raciocínio, a busca autorizada, as ferramentas de código e arquivos e o relatório final. A Skill fornece a metodologia, os portões e os auxiliares determinísticos opcionais. A v5.7 acrescenta uma **camada de fluxo de caixa mensal em quatro contas** (A segurança e poupança, B piso de vida, C investimento necessário, D vida social e consumo livre), com conservação exata em `Decimal`, alocação por prioridade em vez de percentuais fixos, tratamento de múltiplas moedas com falha segura e uma revisão de fim de mês que separa a poupança nova real das transferências internas. Nenhum novo Agente, back-end, agendador, acesso a contas ou autoridade L3 foi introduzido; as camadas v5.3 a v5.6 não foram alteradas, exceto pelo roteamento.

## A. Comparação domínio a domínio (D01–D10)

| ID | Responsabilidade original v0.4 | Implementação e evidência reais da v5.7 | Estado | Lacuna material restante e próxima verificação |
|---|---|---|---|---|
| D01 | Perfil, titularidade de ativos, atualidade das fontes | O bloco de `facts` separa o caixa elegível para segurança, os fundos simulados da PF, os investimentos restritos, o patrimônio líquido da corretora e os valores não recebidos; cada um é contado exatamente uma vez | **PARCIAL / reforçado** | Continuam sendo fatos informados pelo usuário; o código não verifica documentos bancários. |
| D02 | Legalidade jurídica e tributária | `tax_status` carrega KNOWN_NET versus UNKNOWN_TAX_CONDITIONAL de ponta a ponta; os valores antes de impostos tornam condicional todo valor investível, em vez de gastá-lo silenciosamente | **PARCIAL / mantido+** | Nenhuma nova lei ou fórmula tributária; a carga tributária real continua no âmbito do host e de profissionais. |
| D03 | Fluxo de caixa, dívidas, reservas e recursos investíveis | **Núcleo desta versão:** o disponível para alocação = Σ das contas + não alocado (exato, em toda execução); obrigações dentro do piso de vida contadas exatamente uma vez; dívida de custo alto (APR acima do limite) bloqueia o investimento de risco; a lacuna de reserva usa apenas caixa elegível | **PARCIAL / bastante ampliado** | Sem alimentação de contas em tempo real, sem motor de amortização e sem pagamento automático de dívidas. |
| D04 | Metas de ciclo de vida | Metas de curto prazo se vinculam ao pool de finalidades de L3 por meio de `master_plan_links` (`funded_from` com destinações de ativos existentes) sem somar novamente o L2; prazos de metas não são cumpridos por fabricação | **PARCIAL / mantido** | A correspondência atuarial de longo prazo continua no escopo do Plano Mestre. |
| D05 | Evidência e teorias conflitantes | `references/budget-decision-method.md` cita as proporções fixas no estilo 50/30/20 como espantalho rejeitado; as convenções de ordenação são atribuídas como convenções, não como promessas de resultado | **PARCIAL / mantido** | Nenhuma nova afirmação empírica foi introduzida. |
| D06 | Cenários macro | Renda variável tratada com histórico de 6 a 12 meses → faixa de quartis baixo/típico/alto; menos de 6 meses ⇒ INSUFFICIENT_HISTORY, com recusa explícita de afirmações de "renda normal" ou de taxa de retenção | **PARCIAL / melhorado para renda** | A calibração de retornos de mercado não mudou e continua ausente. |
| D07 | Política de investimento e elegibilidade | Investimento financeiro é um *teto condicional*, condicionado à elegibilidade, a dívidas de custo alto, à liquidez e à situação tributária; a capacidade (capital humano) é acompanhada como gasto real separado, sem dupla contagem | **PARCIAL / melhor condicionamento** | A adequação de produtos está explicitamente fora do escopo. |
| D08 | Matemática reproduzível | `four_bucket_math.py` com biblioteca padrão e `Decimal`, centavos quantizados, conservação afirmada em todo plano; códigos de saída da CLI 0/2/3 para OK-CONDITIONAL/DEFICIT/inválido | **PARCIAL / ampliado** | Somente determinístico; sem camada estocástica (por desenho, para orçamento). |
| D09 | Decisões condicionais e responsabilidade | Lista de premissas com fontes USER_INPUT/HEURISTIC_EDITABLE/CALCULATED; saídas em DEFICIT informam a lacuna e a opção de usar a reserva, nunca "poupança negativa"; `no_change_recommended` honesto dentro de uma faixa de 5% | **PARCIAL / melhorado** | A execução continua 100% sob responsabilidade do usuário; nenhuma transferência automática. |
| D10 | Auditoria, revisão e memória | Comando de revisão de fim de mês: variação planejado × real, poupança nova líquida (renda − consumo), exclusão de transferências internas e sinalizador REALLOCATION_NOT_NEW_SAVINGS; memória sem alteração (DESLIGADA por padrão) | **PARCIAL / ampliado** | A revisão depende de valores realizados informados pelo usuário; sem raspagem de contas. |

**Conclusão:** 10/10 domínios mantidos; NENHUM declarado COMPLETO de forma nova; nenhuma exclusão ou rebaixamento. A camada de quatro contas reforça D03/D06/D07/D08/D09/D10 sem alterar o processo v0.4.

## B. Os 12 estados originais — responsável, contribuição e contingência

| Estado | Responsável original e resultado esperado | Contribuição da v5.7 |
|---|---|---|
| `INTAKE` | HOST classifica o escopo e os fatos privados | Novo roteamento de intenção de orçamento (termos de gatilho em chinês no `SKILL.md`: 预算管理 / 收入分配 / 月度复盘, ou seja, gestão de orçamento / distribuição de renda / revisão mensal) carrega apenas o fluxo de quatro contas (divulgação progressiva). |
| `CAPABILITY_CHECK` | HOST descobre as ferramentas reais | A calculadora continua opcional, só com biblioteca padrão e offline; a entrada por stdin é preferida por privacidade. |
| `FACT_VERIFICATION` | HOST separa dinheiro informado de verificado | O bloco de fatos separa rigidamente caixa elegível / saldo simulado da PF / restrito / corretora / não recebido. |
| `JURISDICTION_GATE` | HOST pesquisa a lei aplicável | Sem alterações; imposto desconhecido ⇒ tetos investíveis condicionais. |
| `HOUSEHOLD_SOLVENCY` | HOST verifica gastos, dívidas e reservas | Agora calculado de forma estrutural: piso × alocável, lacuna DEFICIT, meses de lacuna de reserva por heurística (3/6/9, editável pelo usuário). |
| `GOAL_AND_LIFECYCLE` | Metas datadas e dependências | As metas chegam como vínculos de L3; ativos destinados existentes ficam fora da poupança deste período. |
| `EVIDENCE_RESEARCH` | Fontes confiáveis | Referência ao método de orçamento acrescentada; nenhuma evidência fabricada. |
| `MACRO_SCENARIOS` | Premissas de variáveis lentas | Faixa de cenário de renda (baixo/típico/alto) para quem tem renda variável. |
| `CANDIDATE_PLANS` | Linha de base e alternativas | Comparação defensivo / equilibrado / status quo em cada plano; o status quo pode ser sinalizado como INSUSTENTÁVEL. |
| `DETERMINISTIC_AND_STOCHASTIC_VALIDATION` | Aritmética auditável | Conservação exata em `Decimal` afirmada em cada execução; semântica dos códigos de saída. |
| `POLICY_CHECK` | Segurança jurídica e permissões | Nenhuma ação automática de qualquer tipo; o usuário é responsável pela execução. |
| `EXPLAIN_AND_MONITOR` | Apresentação e revisão | Renderização em Markdown e protocolo de revisão de fim de mês com sinalizadores contra dupla contagem. |

**Resultado: os 12 estados originais foram preservados, na ordem. Nenhum estado substituto, nenhum novo controlador, nenhuma autoridade L3.**

## C. Regressão negativa e limites das alegações

- Modelos de proporções fixas são *estruturalmente impossíveis de apresentar como verdade*: todo número deriva da cascata de prioridades sobre os fatos do usuário; as únicas constantes (limite de APR de 8%, fração de preenchimento da lacuna de 0,5, meses de 3/6/9) aparecem em todas as saídas como premissas HEURISTIC_EDITABLE.
- O DEFICIT conserva sobre `living.funded` (dinheiro efetivamente disponível), e não sobre o total do piso não financiado — a invariante vale mesmo no meio de um déficit.
- Soma entre moedas diferentes sem câmbio datado **falha de forma fechada** (saída 3); valores NaN/Infinity/negativos, meses inválidos e `schema_version` errada são rejeitados com erros nomeados.
- Históricos de dois meses não produzem "renda normal" nem alegações de taxa de retenção (verificado por teste); a palavra "retention" só pode aparecer dentro da frase de rejeição.
- Passar em todas as verificações **NÃO** comprova adequação financeira, correção tributária nem melhoria de comportamento; os exemplos sintéticos são apenas ilustrativos.

## D. Testado e não testado

**Verificado localmente:** `tests/test_four_bucket_v57.py` 40/40 (diferenciação entre perfis, conservação em todo plano, déficit, condicionalidade, rejeições de falha fechada, sinalizadores de revisão, stdin ≡ arquivo, precedência de substituições, bloqueio por excesso de alocação, ausência de evidência de proporção fixa); fumaça dos 8 exemplos sintéticos; verificador de arquitetura com `--strict`; regressão completa das suítes anteriores e do manifesto (ver `docs/TEST_REPORT_v5.7.md`).

**NÃO TESTADO / NÃO EXECUTADO:** E2E autenticado no host Codex ou Claude Code com dados privados reais de um usuário; A/B independente entre Skill e sem Skill para aderência ao orçamento; revisão por CFP licenciado; integração ao vivo com bancos ou corretoras (proibida por desenho); agendamento automático (proibido). As heurísticas de reserva de 3/6/9 meses são convenções de ordenação, não ótimos calibrados.
