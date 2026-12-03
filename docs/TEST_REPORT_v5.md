# Relatório de testes locais da v5 (2026-10-11)

**Versão testada**: `Wealth Planner Skills v5.0.0 — Developer Preview`.

## Testes automáticos

- Testes da Skill antiga: **46 aprovados** (regressão do CLI e da matemática da v0.1–0.3 e da jurisdição/teoria).
- Testes do repositório, incluindo a v0.4 e a nova v5: **86 aprovados** (27 da v0.4 antiga + 59 da v5 e testes adicionais de limite).
- **132 casos de unittest aprovados no total, executados localmente**.
- Compilação Python (`compileall`) das novas bibliotecas e do CLI: aprovada.
- JSON Schema draft 2020-12: schemas de perfil e de modelo válidos. Cinco exemplos sintéticos de perfil e dois pacotes de cenários validados.
- Cinco execuções do CLI com casos sintéticos de cidades e PF: aprovadas. Portabilidade da v5 em pasta única: testada sem a raiz do repositório.

### Falhas cobertas

- Saldos nominais simulados de PF tratados como renda ou patrimônio líquido pessoal; renda apenas bruta;
- agregação de moedas diferentes e renda sem moeda declarada;
- recibos de fonte falsos, permissões indisponíveis, domínios oficiais suspeitos ou datas de vigência de lei futuras;
- contexto de conflito teórico e verificação de residência fiscal em vários países;
- covariância não finita ou incompatível, validação de premissas do usuário, cronograma tributário mal especificado;
- reprodução por semente (seed), aritmética da heurística de independência financeira, metas de anuidade, probabilidades geradas pelo modelo protegidas;
- mudanças de renda, região, ano fiscal ou premissas do modelo disparam revisão; um run_id inalterado permanece estável;
- portabilidade da pasta da Skill independente, tanto no CLI antigo quanto no novo.

### Não coberto e não afirmado

- Teste de ponta a ponta ao vivo nos hosts Claude Code e Codex (lista separada, **não executada**).
- Busca ao vivo e interpretação de leis tributárias oficiais, nem auditoria de declarações de imposto reais.
- Integrações com bancos ou carteiras reais, teste de penetração em produção, parecer de advogado.
- Calibração de previsões históricas, backtesting de regimes de mercado e caudas pesadas, probabilidades empíricas de sucesso na aposentadoria.

Veja `tests/host_e2e/README.md` e `docs/MATURITY_AND_GAPS.md`. Passar nos testes locais não equivale a uma certificação de consultoria financeira profissional.
