# Wealth Planner v5.4 — valor de decisão mensurável, não platitudes financeiras

## Objetivo de aceitação do produto

A diferença entre **uma resposta genérica de modelo** e o Wealth Planner não está em quantas citações teóricas aparecem, mas em saber se ele diagnostica a restrição vinculante do cliente, compara alternativas defensáveis e altera decisões humanas reais sob restrições legais, de liquidez e de ciclo de vida. **O valor pode ser maior segurança financeira ou a decisão adequada de manter o plano atual, e não necessariamente um retorno de investimento maior.**

Um bom entregável de plano completo tem um cartão *Comportamento → Mecanismo → Valor → Comprovação* para cada recomendação substantiva. O cartão inclui a situação atual, a ação proposta, quem faz e quando, o fluxo de caixa plausível do responsável ou o benefício não monetário de risco, pelo menos uma alternativa e um trade-off, o estado da implementação, uma métrica observável e a periodicidade de acompanhamento. A consequência pode depender de evidência/autorização e não ser pessoalmente adequada enquanto lacunas materiais não forem resolvidas.

### Categorias de avaliação

1. **Percepção diagnóstica:** qual restrição limitante foi encontrada que uma resposta genérica poderia deixar passar?
2. **Impacto contrafactual:** o que muda se o usuário não fizer nada? Mostre orçamentos e premissas comparáveis.
3. **Matemática correta:** transferências de caixa para investimentos são realocação, não riqueza nova; novos recursos e crescimento condicional de investimentos são separados.
4. **Qualidade da decisão:** cobre custo de oportunidade, bem-estar, obrigações ocultas e capacidade pessoal de risco; recusar uma proposta duvidosa é permitido.
5. **Qualidade da execução:** responsáveis e ações observáveis, com marcos, e não "melhorar os hábitos financeiros".
6. **Integridade das evidências:** normas primárias datadas quando necessário, informado versus verificado, cenário versus observado, nenhum modelo futuro tratado como renda.
7. **Retorno:** na revisão seguinte, medir a renda, os gastos e as variações de patrimônio observados e o erro de previsão, sem afirmar causalidade a partir de correlações.

A Skill **não** estima valor financeiro causal sem um desenho de comparação confiável. Não afirma que a literatura clássica de finanças comportamentais garante a adesão do usuário, nem que um retorno fixo de 5% seja uma previsão. A profundidade na escolha de produtos de investimento permanece propositalmente inalterada nesta versão.

### Responsabilidades

O host Codex/Claude pesquisa, raciocina, compara e produz o relatório do cliente com as ferramentas disponíveis. As instruções da Skill codificam o método de diagnóstico e de valor; o `value_math.py` opcional, que usa apenas a biblioteca padrão, verifica os cenários de valor futuro pareados, e o `value_quality.py` audita os cartões de valor estruturados. Toda memória pessoal continua opcional, com L1/L2 (nenhuma gravação na instalação), e sem ações autônomas de corretora, impostos ou finanças.

**Benchmark real em host com Skill ativada versus desativada, às cegas:** `tests/skill_vs_baseline/MEASURE_VALUE_v5.4.md`; status **NOT_RUN** até que as sessões pareadas sejam pontuadas. As verificações estáticas e os controles de qualidade não mostram ganhos para o usuário final.
