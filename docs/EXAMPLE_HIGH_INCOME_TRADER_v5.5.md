# v5.5 caso sintético: ponto de partida do planejamento financeiro completo de um trader transfronteiriço com PF e corretora própria

> **Totalmente fictício, apenas para demonstrar o método de trabalho.** Todos os números vêm de `examples/v5.5-crossborder-mixed-trader-SYNTHETIC.json`; não são extratos de cliente, cálculo tributário nem recomendação de produto.

## O que o cliente informou / o que é desconhecido

- Cidade de residência na China continental; os recebimentos PF em conta bancária pessoal, **informados pelo usuário**, são de USD 24.000 por mês; não há extrato bancário real lido.
- Faixa de lucro mensal da corretora pessoal de USD 15.000 a 70.000, **informada pelo usuário**, com status de realização desconhecido; **não é tratada como caixa bancário nem somada ao patrimônio líquido da corretora**.
- Despesas explícitas atuais: aluguel USD 1.800, custo de vida básico USD 1.250, parcela do financiamento do veículo USD 900; a despesa anterior de lazer de USD 700 por mês ainda não foi confirmada novamente.
- **Desconhecidos:** caixa bancário livre, patrimônio líquido da corretora na data, saldo devedor do financiamento do veículo, taxas e condições de quitação antecipada, custos totais da atividade de trading e os impostos reais em cada jurisdição.

## Duas tabelas, que não devem ser unidas em um único número de renda

| Fluxo de caixa (USD por mês) | Versão com as despesas explícitas | Versão com a despesa antiga de lazer ainda ativa |
|---|---:|---:|
| PF recebida no banco, informada pelo usuário | 24.000 | 24.000 |
| Consumo já explícito + parcela do financiamento do veículo | 3.950 | 3.950 |
| Despesa antiga de lazer | não confirmada | 700 |
| **Diferença condicional de caixa antes de impostos e custos operacionais** | **20.050** | **19.350** |

Esses valores **não são o caixa final investível depois de impostos**: os custos operacionais e os impostos pessoais e a origem dos ativos ainda não podem ser verificados. Os lucros da corretora de USD 15 mil a 70 mil **não foram incluídos** no fluxo de caixa.

| Instantâneo de ativos e passivos | O que pode ser determinado nesta etapa |
|---|---|
| Saldo bancário atual disponível livremente | DESCONHECIDO |
| Patrimônio líquido real da corretora pessoal, e se há financiamento | DESCONHECIDO |
| Saldo devedor do financiamento do veículo, taxa de juros / condições de quitação antecipada | DESCONHECIDO |
| Patrimônio financeiro pessoal líquido | DESCONHECIDO; não deve ser deduzido a partir do lucro mensal |

## A reserva de caixa ainda não está constituída

Usando como **cenário de demonstração** uma reserva editável de 12 meses de necessidades de caixa: a necessidade de caixa de 12 meses para o custo de vida básico e a parcela do veículo é de USD 47.400; se a despesa de lazer continuar, de USD 55.800. Isto é apenas uma meta; sem saldo bancário líquido conhecido, não é possível afirmar que "a reserva fica pronta em um mês". O prazo real também depende de impostos, capital operacional e outras pessoas que dependam do usuário.

## Três decisões patrimoniais realmente diferentes

**A. Priorizar a conferência e a proteção:** conciliar os recebimentos PF efetivamente creditados no banco, o patrimônio líquido da corretora e a margem, o financiamento e os custos operacionais; por enquanto, não assumir um valor investível sem comprovação. Vantagem: reduz o risco de lacunas de liquidez e tributárias; desvantagem: custo de oportunidade no curto prazo, com menos exposição a novos riscos de mercado.

**B. Liberar capital pessoal de longo prazo depois de validar:** após confirmar os impostos, as necessidades de vida/metas de curto prazo e o capital operacional, definir uma estratégia de transferência para ativos de longo prazo com base no **resultado real após impostos**, com um indicador de "novo capital de longo prazo retido"; não confundir a transferência de conta bancária para a corretora própria com crescimento do patrimônio. Vantagem: reduz a dependência do patrimônio em relação ao negócio de trading; desvantagem: pode reduzir o capital disponível para negociação e os ativos de longo prazo continuam sujeitos a oscilações.

**C. Manter mais capital para a atividade de trading:** se for possível comprovar o capital operacional necessário e um orçamento de risco completo, pode-se estudar a retenção de mais recursos no negócio; desvantagem: maior exposição a quedas simultâneas de renda e de patrimônio, além de dependência da infraestrutura de trading. **Não se pode provar um retorno futuro de longo prazo com base em alguns meses de lucro alto.**

## Estresse combinado

Em uma hipótese em que o pagamento da PF é interrompido por 6 meses, a corretora cai ao mesmo tempo e não pode ser liquidada imediatamente, enquanto o financiamento e as despesas de vida continuam e os impostos podem vencer: para o usuário fictício, as necessidades de caixa dos 6 meses são de pelo menos USD 23.700 (ou USD 27.900 com o lazer), e as de 12 meses são de USD 47.400 / USD 55.800. **Isso mostra apenas a necessidade de caixa, e não prova que o usuário conseguirá sobreviver.** Como o caixa real disponível é desconhecido, não é possível calcular a probabilidade de não ser forçado a vender títulos nem o número de meses em que se consegue se manter.

## Ações de 30 / 90 / 365 dias, com medição (nenhuma executada ainda)

| Período | Ação do usuário (ainda não executada) | Evidência observável |
|---|---|---|
| 30 dias | Reunir, mês a mês, os recebimentos PF creditados no banco, o patrimônio líquido, o lucro realizado e não realizado e as movimentações da corretora, o saldo e as condições do financiamento do veículo, as despesas necessárias e os custos operacionais; conferir com um profissional as obrigações tributárias locais | Um balanço patrimonial com titularidade correta, evitando dupla contagem entre transferências internas e lucros |
| 90 dias | Escolher a política A ou B depois que os impostos e as necessidades de caixa de curto prazo estiverem claros, registrando quanto do capital de negociação e quanto do patrimônio de longo prazo ficará retido | Cada mês: **novo capital de longo prazo retido**, percentual de cobertura da reserva e exposição ao risco; transferências internas não contam como riqueza nova |
| 365 dias | Revisar os 12 meses de resultados reais, separando recebimento externo, custo de vida, impostos, resultado da negociação e retorno de investimentos | Variação real dos ativos efetivamente detidos, com a origem de cada mudança (comportamento, preço de mercado ou transferência interna) identificada |

**Ação real executada, aumento de patrimônio real e valor atribuível à Skill = nenhum deles observado.** Este caso apenas demonstra que cada recomendação deve dizer qual decisão muda, qual mecanismo financeiro a sustenta e como sua execução será comprovada.

## Relação com a arquitetura original

Os domínios usados aqui, D01, D02, D03, D04, D08, D09 e D10, pertencem aos dez domínios profissionais da arquitetura original v0.4. D05 (teoria), D06 (macro) e D07 (seleção de investimentos) são mantidos, mas não foram chamados neste caso porque não havia meta específica que os justificasse. O host faz toda a pesquisa real e os julgamentos; a Skill fornece apenas as regras e as ferramentas aritméticas opcionais.
