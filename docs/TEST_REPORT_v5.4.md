# Wealth Planner Skill v5.4.0 — relatório de testes locais executados

**Data:** 2026-10-12. **Branch/origem:** snapshot de desenvolvimento derivado da v5.3.0 local (o GitHub público observado na main era a v5.2, SHA `074960d`). **Linha de base arquitetural original v0.4:** SHA256 inalterado `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`.

## Testes efetivamente executados neste ambiente de desenvolvimento

| Teste | Resultado | Escopo importante |
|---|---|---|
| `python tools/check_architecture.py --strict` | **PASS**, 10/10 domínios e 12/12 estados | Verificações estáticas de arquivos e instruções; não comprova completude profissional |
| `python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q` | **46 PASS** | Testes unitários do programa legado |
| `python -m unittest discover -s tests -p 'test_*.py' -q` | **208 PASS** | v5, v5.2, v5.3 + **44 testes sintéticos de comportamento/valor da v5.4** |
| **Total** | **254 PASS** | Não comprova que clientes reais enriqueçam |
| Cinco casos financeiros sintéticos | **5/5 PASS** | Quatro cidades + simulação de PF; regras tributárias NÃO verificadas |
| v5.4 status quo com retorno fixo versus mudança | **PASS** | Comparação própria de caixa + investimentos; exemplo hipotético com 0% e 5% |
| v5.4 realocação de caixa para investimento | **PASS** | 0 de capital principal novo retido; ganho de ações apenas hipotético; com retornos iguais de caixa e ações, nenhuma riqueza nova |
| v5.4 revisão de antes e depois observados | **PASS** | Regras de data de referência e de fonte, não atribuição causal |
| v5.4 qualidade de valor: bom versus deliberadamente fabricado | **PASS** | Exemplo matematicamente inconsistente e apresentado como observado foi rejeitado |
| v5.4 titularidade de renda, impostos e proteções de liquidez | **PASS** | Base de renda simulada pela PF rejeitada, imposto provisório sinalizado, reservas protegidas, sobreinvestimento inválido recusado |
| Compilação Python | **PASS** | Apenas sintaxe |
| Ferramenta real do Codex + entrega de valor do relatório | **NOT_TESTED** | Exige host real e ferramentas autorizadas |
| Comportamento real do Claude Code e acompanhamento de memória | **NOT_TESTED** | Exige host real instalado e leitura/gravação aprovadas pelo usuário |
| Comparação cega com Skill ligada versus desligada, mesmo modelo | **NOT_RUN** | Exige pontuação independente futura; ver `tests/skill_vs_baseline/MEASURE_VALUE_v5.4.md` |
| Crescimento observado da riqueza atribuível a esta Skill | **NOT_PROVEN** | Projeções e snapshots antes-depois não identificam causalidade |

## Regressão numérica sintética exata

Entrada: renda líquida mensal de CNY 20 mil, despesas essenciais de 8 mil, discricionárias de 7 mil antes e 4 mil na proposta, 50 mil já investidos e 50 mil de caixa de emergência segregado, aporte proposto de 8 mil investidos contra 5 mil antes, retorno anual **assumido** da carteira de 5%, caixa parado a 0%, horizonte de 20 anos, inflação de 2,5%. Resultado, excluindo a mesma reserva protegida nos dois braços: linha de base CNY 2.161.687,31; intervenção CNY 3.379.100,77; diferença ilustrativa total de CNY 1.217.413,46 = CNY 720.000 de dinheiro novo retido + CNY 497.413,46 de crescimento de mercado **hipotético**. (Com retorno anual de 0%, a diferença é de CNY 720.000.)

**Nenhum usuário implementou este exemplo; estes números NÃO demonstram nenhum retorno real desta Skill.** Mesmo fórmulas corretamente implementadas não estabelecem que o comportamento seja apropriado, viável ou causado pela Skill.

## Limitações de evidência e de risco

- Não há calculadoras tributárias ao vivo por jurisdição nem calibração validada de mercado de capitais de longo prazo; 5% **não** é uma previsão.
- Fluxos mensais fixos e retornos anuais fixos desconsideram o risco do caminho de mercado, a incerteza, o efeito dos impostos, a utilidade para a família e todas as mudanças de passivos em aberto.
- Mudanças de salário, de poupança e de saldos de ativos podem resultar de retornos de mercado sem relação, doações, eventos familiares, transferências de ativos e resultados tributários. O comando de revisão emite explicitamente `claim_of_causal_effect: NOT_ESTABLISHED`.
- `value_quality.py` verifica apenas a estrutura e uma identidade. Um plano bem formatado, mas inadequado, pode passar. Ainda não há comparação cega entre hosts.
- Os testes unitários foram executados localmente com o interpretador Python disponível. A matriz de Python 3.10 a 3.13 do GitHub Actions só contará como testada depois de uma execução remota verificada no commit efetivamente enviado.

**Rótulo de versão:** Developer Preview. Comparação com a arquitetura original em `docs/ARCHITECTURE_ALIGNMENT_v5.4.0.md`. Os testes ponta a ponta no host real e as tarefas de benchmark continuam abertos e explicitamente pendentes.
