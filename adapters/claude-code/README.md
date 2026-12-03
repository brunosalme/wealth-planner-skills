# Integração com Claude Code — Wealth Planner Skill v5.7 Developer Preview

Coloque o diretório inteiro `skills/personal-finance-planner/` em um local de Skills do Claude Code no nível do usuário (`~/.claude/skills/personal-finance-planner/`) ou do projeto. Consulte a documentação da sua versão do Claude Code e as permissões disponíveis.

**O host executa; a Skill orienta.** Para um pedido completo de planejamento financeiro, o Claude deve carregar `SKILL.md` e `workflows/professional-consultation.md` e, então, realizar uma entrevista de cliente com escopo definido, diagnóstico de causa raiz, duas ou mais decisões materialmente diferentes, cálculos financeiros condicionais, entrega acionável de 30/90/365 dias e revisão sob demanda. Ele **não** deve simplesmente resumir o diretório de referências teóricas como se fosse o entregável.

Exemplo de prompt sintético de cliente:

> Use `personal-finance-planner` para um **diagnóstico financeiro profissional completo** de uma pessoa de 28 anos em Shenzhen: renda líquida hipotética de CNY 20.000/mês, despesas essenciais de CNY 8.000, gastos discricionários de CNY 3.000, sem dívidas, caixa sem restrição de CNY 100.000, meta de CNY 1 milhão em cinco anos. Qual é a verdadeira restrição? Compare manter o prazo com estendê-lo, considerando liquidez de emergência, premissas matemáticas e próximas ações observáveis.

Se autorizado, o Claude pode executar os scripts incluídos `scripts/consultation_math.py` e `scripts/plan_quality.py` para verificações aritméticas e de qualidade. Esses scripts **não** constituem um modelo independente nem um consultor jurídico ou financeiro. Instalar uma Skill não concede permissão de rede, de acesso a contas, de persistência de dados, de negociação nem de agendamento recorrente.

**Pedidos de orçamento em quatro contas da v5.7** (gestão de orçamento / distribuição de renda / revisão mensal): o Claude deve carregar apenas `workflows/four-bucket-cashflow.md` e pode executar, sobre dados privados fornecidos pelo usuário via stdin:

```bash
python skills/personal-finance-planner/scripts/four_bucket_math.py plan --input -   # saída 0 OK/CONDITIONAL, 2 DEFICIT, 3 inválido
python skills/personal-finance-planner/scripts/four_bucket_math.py review --input -
```

Teste E2E real no host Claude Code e avaliação cega Skill-versus-baseline: **NOT_TESTED** até serem efetivamente executados e documentados.
