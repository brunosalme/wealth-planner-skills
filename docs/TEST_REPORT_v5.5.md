# Wealth Planner Skill v5.5.0 — testes de execução real e lacunas remanescentes

**Data:** 2026-10-12. **Diretório de desenvolvimento local:** `wealth-planner-skills-v5.5-working`, baseado na main pública do GitHub `ae0f043f0e19ef49c8915fd2a53e324d10561245` (v5.4.0). **Linha de base original:** v0.4 SHA256 `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`, não alterada. **Este relatório é uma aceitação de desenvolvimento local, não uma certificação profissional do produto.**

## Resultados reais de execução

| Item de aceitação | Resultado da execução | Evidência e limites |
|---|---|---|
| Verificação arquitetural estrita original v0.4 `python tools/check_architecture.py --strict` | **PASS** | SHA do texto original inalterado; D01–D10 10/10; doze estados 12/12. Apenas verificação estática |
| `unittest discover` da subpasta da Skill original | **46/46 PASS** | Regressão da lógica e dos scripts originais |
| `unittest discover` da raiz do repositório | **250/250 PASS** | A v5.5 inclui 42 testes sintéticos de conciliação e de limiares de relatório |
| **Total de testes independentes** | **296/296 PASS** | Sem dados reais de usuários nem validação de desempenho real de investimentos |
| Smoke CLI dos 5 casos financeiros históricos | **5/5 PASS** | Shenzhen, Xangai, Nova York, Chicago e CN/HK/PF; todos sintéticos/demonstrativos, não representam cálculo tributário vigente |
| Caso positivo do CLI de conciliação contábil da v5.5 | **PASS** | PF com $24k informados pelo usuário como entrada; gasto atual de $3.950, com variante que inclui lazer antigo de $4.650; tributos e custos operacionais desconhecidos, portanto caixa investível **UNKNOWN** |
| Caso positivo do portão de qualidade do plano da v5.5 | **PASS** | Pelo menos duas decisões diferenciadas, cascata de recursos, risco conjunto de interrupção de renda com queda da corretora e ações de 30/90/365 dias |
| Casos negativos deliberados da v5.5 | **PASS (devem ser recusados)** | Conta simulada da PF e transferência interna da corretora tratadas como nova renda, alíquota tributária inventada, liquidez fictícia, patrimônio líquido errado e soma de moedas diferentes foram recusados (testes unitários) |
| Guardas de campos e valores | **PASS** | Valores em `Decimal`; datas inválidas, despesas negativas, IDs duplicados e moedas não conferíveis foram recusados |
| Verificação de versão | **PASS (especificação local)** | Relatório sintético com `skill_version_loaded = 5.5.0`; não é possível certificar automaticamente que o host carregou a versão correta |
| Verificação de sintaxe Python do código-fonte local | **PASS** | Ambiente Python local; não representa segurança em outras plataformas |
| Pesquisa e fluxo de autorização reais no Codex / Claude Code | **NOT_TESTED** | É preciso instalar e executar `tests/host_e2e/ACCEPTANCE_TRADER_v5.5.md` |
| Pesquisa tributária jurídica real, adequação e revisão especializada de investimentos/tributos | **NOT_VERIFIED** | Não há fatos de residência fiscal do usuário nem extratos autorizados de corretora ou banco |
| Comparação cega Skill versus IA nativa | **NOT_RUN** | Não se pode afirmar que o modelo com Skill tenha competência profissional real superior ao modelo sem Skill |
| Melhoria financeira real do usuário e retorno de investimentos | **NOT_PROVEN** | Há apenas cenários condicionais de demonstração, que não estabelecem causalidade de retorno |

## Casos específicos de prevenção de erros

1. O saldo bancário de PF informado pelo próprio usuário, de $24.000 por mês, é tratado como caixa externo `USER_REPORTED` provisório; sem comprovação por extrato, `documented_external_received = 0`. O intervalo de lucro mensal da corretora, de $15.000 a 70.000, não pode voltar a ser contado como novo caixa bancário; porém, **se o patrimônio líquido da conta for de fato de propriedade beneficiária do usuário, ele deve entrar na tabela de ativos**.
2. Os gastos atuais em caixa são de $3.950 por mês; o gasto de viagens de $700 por mês, ainda não confirmado de novo, aparece como estimativa. O cenário mantém as duas versões ($3.950 e $4.650), sem descartar silenciosamente o histórico de despesas nem fingir que ele continua.
3. As reservas de caixa essencial de 12 meses, $47.400 ou $55.800 com o lazer, são apenas metas de demonstração; enquanto o caixa livre atual for desconhecido, o sistema informa a lacuna de reserva e os meses de sobrevivência como **UNKNOWN**, sem afirmar que "basta um mês para formar a reserva".
4. Com tributos e custos operacionais desconhecidos, `conditional_new_long_term_cashflow_ceiling` permanece `null`; o sistema não trata a faixa de 35% a 45% como lei tributária, e também não usa isso para interromper de forma rígida todas as análises de risco e de fluxo de caixa.
5. A parcela do financiamento do veículo entra integralmente no fluxo de caixa; ela inclui juros e amortização de principal, por isso não pode ser descrita inteiramente como consumo. A transferência de recursos da corretora para o banco é uma mudança de localização do ativo, e não um aumento do patrimônio líquido.
6. Quando o usuário informa caixa, patrimônio da corretora e saldo do carro, o sistema calcula `known_components_subtotal_NOT_TOTAL_NET_WORTH`, e **nunca afirma que se trata do patrimônio líquido familiar completo**, pois faltam outros ativos, reservas de impostos e passivos.

## Limites de publicação e de privacidade

- A v5.5 reforça o fluxo de orientação de consultoria profissional, mas **não inicia um Agente LLM próprio nem roda em segundo plano**. Pesquisa, conferência e aprovação do usuário são responsabilidade do host.
- Todos os dados de teste públicos são sintéticos e não contêm contas de usuários reais; transações e extratos bancários reais não devem ser gravados no repositório Git público.
- A criptografia opcional da memória em Python é um componente independente; esta versão **não afirma** que uma nova revisão de chaves e de ACL entre sistemas tenha sido aprovada.
- A ferramenta de escrita na main do GitHub não estava disponível nesta rodada; a entrega foi feita como código-fonte local candidato a release e pacote ZIP instalável da Skill. **Não se afirma que a v5.5 tenha sido enviada.**

**Comparação item a item com a linha de base:** `docs/ARCHITECTURE_ALIGNMENT_v5.5.0.md`. **Exemplo executado:** `docs/EXAMPLE_HIGH_INCOME_TRADER_v5.5.md`. **Teste no host real pendente:** `tests/host_e2e/ACCEPTANCE_TRADER_v5.5.md`.
