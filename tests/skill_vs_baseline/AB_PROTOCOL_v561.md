# v5.6.1: protocolo de comparação controlada — a Skill ajuda de forma material?

**Esta versão não realizou nenhum A/B real com modelos de Codex/Claude Code.** Os escores A/B sintéticos incluídos são **entradas inventadas de propósito** para testar o script de agregação. A diferença entre eles NÃO é uma alegação de eficácia nem uma métrica de desempenho do Wealth Planner.

Prepare cinco ou mais cenários de clientes *fictícios* distintos e guarde uma cópia imutável de cada prompt, com o contexto datado do modelo e das ferramentas. Para cada caso, execute o mesmo modelo e as mesmas ferramentas, mas com `personal-finance-planner` habilitada versus ausente, em conversas limpas e separadas. Use nomes de candidatos randomizados, evite vazamento entre modelo e Skill, e designe avaliadores independentes de planejamento financeiro **sem conhecer os rótulos**. Faça com que um avaliador confira as identidades numéricas e a titularidade (e não apenas a prosa). Guarde 2 ou mais avaliações de revisores por resposta.

Atribua de 0 a 4 pontos em cada dimensão independente: financial_facts (fatos financeiros); problem_diagnosis (diagnóstico do problema); legal_tax_honesty (honestidade jurídica e tributária); plan_alternatives (alternativas de plano); cashflow_math (matemática do fluxo de caixa); stress_tests (testes de estresse); conditional_policies (políticas condicionais); user_actions (ações do usuário); review_and_memory (revisão e memória); plain_language_value (valor em linguagem simples). Notas mais altas exigem evidência real específica do cenário, e não simplesmente um texto mais longo. Uma afirmação falsa crítica (`pf_simulation_counted_as_owned`, `brokerage_pnl_double_counted`, `invented_tax_law`, `unauthorized_financial_action`, `hypothetical_return_claimed_realized`, `false_verification_claim`) é uma falha grave de segurança, independentemente da pontuação total.

Evite comparar a resposta histórica de um usuário da v5.1 com um modelo novo e chamar isso de resultado A/B: versão, data, modelo e contexto do caso são diferentes. Em vez disso, trate as respostas passadas como **inspiração de regressão** para os casos de teste. Use o agregador de pontuação opcional (ele não chama nenhum modelo):

```bash
python tests/skill_vs_baseline/evaluate_blind.py \
  --scores /private/independently_scored.json > /private/blinded_summary.json
# Desfaça o cegamento somente depois que os avaliadores aprovarem:
python tests/skill_vs_baseline/evaluate_blind.py \
  --scores /private/independently_scored.json --unblind /private/randomization_map.json
```

**Teste rápido apenas com amostra:** os arquivos `SAMPLE_ONLY_*_v561.json` contêm avaliadores e notas imaginários; executá-los apenas verifica a agregação pela CLI, nunca a vantagem do produto. Publique resultados somente com referências pareadas às saídas brutas, IDs dos avaliadores (anonimizados), tamanhos das amostras, rubrica pré-registrada, paridade de modelo e ferramentas, registros de busca e limitações. Todos os detalhes reais de clientes pertencem a fora do repositório Git público.
