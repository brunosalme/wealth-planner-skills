# Wealth Planner v5.4 — comportamento financeiro e acúmulo de riqueza incremental no planejamento (demonstração fictícia)

**O cenário usa apenas dados hipotéticos; nenhuma conta financeira real foi lida, e este não é uma prova de melhoria real.** Em outubro de 2026, o período de trabalho de 20 anos, o retorno líquido anual fixo de 5% sobre investimentos, o retorno de 0% sobre valores não investidos e a inflação de 2,5% são todos parâmetros de cálculo, não previsões futuras.

## As duas escolhas do usuário

Renda líquida mensal após impostos: ¥20.000; despesas essenciais: ¥8.000; reserva de emergência já protegida: ¥50.000 (meta assumida: ¥48.000); ativos de longo prazo já existentes: ¥50.000; o capital da conta pertence ao usuário e não há outro caixa líquido.

**Alternativa A (manter como está):** gastos não essenciais de ¥7.000 por mês e investimento de longo prazo de ¥5.000.

**Alternativa B (apenas se não prejudicar a qualidade de vida):** gastos não essenciais reduzidos para ¥4.000 por mês e investimento de longo prazo aumentado para ¥8.000. Aqui se supõe que os ¥3.000 economizados vêm de gastos realmente ajustáveis; se o corte prejudicar seriamente a saúde, a vida social ou a família, a alternativa pode não ser adequada.

As duas alternativas usam o mesmo capital inicial, a mesma moeda, o mesmo retorno e o mesmo prazo; supõe-se que os aportes mensais são feitos no fim de cada mês, sem resgates. O patrimônio financeiro simulado **não inclui** a reserva de ¥50.000 mantida igualmente nas duas alternativas.

| Tempo | Alternativa A (sem reserva) | Alternativa B (sem reserva) | Capital novo retido | Ganho de retorno hipotético | Diferença entre alternativas |
|---|---:|---:|---:|---:|---:|
| 1 | ¥11,39 mil | ¥15,07 mil | ¥3,60 mil | ¥0,08 mil | ¥3,68 mil |
| 5 | ¥40,29 mil | ¥60,63 mil | ¥18,00 mil | ¥2,34 mil | ¥20,34 mil |
| 10 | ¥85,33 mil | ¥131,64 mil | ¥36,00 mil | ¥10,31 mil | ¥46,31 mil |
| 20 | ¥216,17 mil | ¥337,91 mil | ¥72,00 mil | ¥49,74 mil | ¥121,74 mil |

**Diferença em 20 anos: ¥1.217.413,46**, que inclui **¥720.000,00 de capital efetivamente retido a mais** e **¥497.413,46 de crescimento de mercado** sob a premissa fixa de 5%. A diferença, trazida ao poder de compra de 2026, equivale a cerca de **¥742.952,06**. Se o retorno real do investimento fosse zero, a diferença patrimonial adicional seria exatamente 720.000 yuans. Tudo isso continua sendo uma hipótese que ainda não aconteceu.

**Não se pode escrever "a Skill ajudou o usuário a criar ¥1,2174 milhão": o comportamento ainda não foi executado e o retorno ainda não ocorreu.**

## Contraexemplo essencial: investir mais não é acumular mais capital

Outra alternativa: o usuário já poupa ¥8.000 por mês, mas investe apenas ¥5.000 e guarda os ¥3.000 restantes como dinheiro comum. Se esse valor for apenas transferido para ações ou ETFs, as duas alternativas retêm **o mesmo capital novo por mês**, e a diferença de capital novo em 20 anos é de **¥0,00**. Com as premissas de 5% para investimentos e 0% para caixa, a realocação entre investimento e caixa gera uma diferença condicional de **¥497.413,46**, mas com risco de mercado maior. Isso não pode ser chamado de "riqueza nova obtida por economia", nem tratado como retorno certo.

## Como verificar o comportamento real?

**Comportamento recomendado (ainda não ocorreu):** nos 30 dias seguintes, levantar os gastos ajustáveis e, após confirmação do usuário, fazer um teste reversível de um mês; a cada mês comparar o salário efetivamente recebido, os gastos reais, o saldo da reserva, os aportes efetivamente feitos e a satisfação com a vida, observando se pelo menos por 3 meses seguidos sobra mais dinheiro retido. Impostos, dívidas e retorno dos investimentos precisam ser verificados separadamente.

**Acompanhamento simulado:** se o usuário informar depois que os gastos mensais caíram de ¥7.000 para ¥4.000 e os aportes subiram de ¥5.000 para ¥8.000, a calculadora de revisão pode registrar o saldo **observado** adicional de +¥3.000 por mês; mas isso não prova que o retorno do investimento se deve à Skill. Um resultado real exige conferir também as variações de salário, gastos inesperados, ganhos e perdas de mercado e a avaliação dos ativos.

## Lista de valor

| Valor | Comportamento esperado | Indicador verificável | O que pode ser afirmado hoje |
|---|---|---|---|
| Retenção de caixa | Deixar de gastar ¥3.000 de consumo de baixo valor | Saldo líquido mensal real | **Ainda não ocorreu** |
| Juros compostos | O dinheiro retido participa de investimentos de longo prazo | Aportes mensais efetivos e retorno após impostos e taxas | **Apenas simulação condicional** |
| Segurança financeira | Não usar a reserva de ¥50.000 | Número de meses de despesas essenciais que a reserva cobre | **Apenas o pressuposto de entrada foi validado** |
| Qualidade de vida | Cortar gastos sem afetar o que é importante | Satisfação com o consumo / estresse relatado pelo usuário | **Desconhecido; precisa de avaliação do usuário** |
| Custos de investimento e impostos | Cumprir as regras locais e controlar taxas | Notas reais de taxas e legislação tributária aplicável ao ano | **Não estudado nesta versão** |
| Atribuição | Separar a renda, o câmbio e as variações de mercado | Registros do mesmo período e contrafactual confiável | **Não é possível confirmar a causalidade** |

O arquivo de entrada completo e verificável por cálculo está em `skills/personal-finance-planner/examples/v5.4-spending-behavior-SYNTHETIC.json`; o código está em `scripts/value_math.py`; a verificação de conformidade dos cartões de valor está em `scripts/value_quality.py`. Esta versão **reforça D03/D04/D08/D09/D10**, sem alterar os 10 domínios e os 12 estados originais, e não chama outro Agente por conta própria.
