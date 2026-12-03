# Cinco casos fictícios: validação entre jurisdições e por faixas de risco da mesma Skill

**Lembrete**: as rendas líquidas de 2026 abaixo são cenários de entrada definidos manualmente; não são um cálculo legal de impostos e encargos. Os resultados de 20 anos são valores fictícios gerados por parâmetros de simulação, sem calibração com dados de mercado; as probabilidades são proporções dentro do modelo, e não chances reais de atingir a meta.

|Cidade|Moeda|Renda líquida mensal assumida|Despesa mensal|Saldo condicional mensal|Mediana do poder de compra no cenário-base em 20 anos|Proporção de atingimento da meta dentro do modelo|Situação tributária|
|---|---|---:|---:|---:|---:|---:|---|
|shenzhen|CNY|15.800|9.750|6.050|1.786.239|93,2%|PROVISIONAL_TAX_UNVERIFIED|
|shanghai|CNY|15.700|11.950|3.750|1.128.824|61,7%|PROVISIONAL_TAX_UNVERIFIED|
|new-york|USD|12.800|7.150|5.650|1.577.256|88,8%|PROVISIONAL_TAX_UNVERIFIED|
|chicago|USD|13.700|5.500|8.200|2.294.437|98,7%|PROVISIONAL_TAX_UNVERIFIED|

**Limite de comparação**: moedas diferentes não podem ser comparadas diretamente em valores absolutos, patrimônio líquido, benefícios ou poder de compra. Um salário de 20 mil yuans e um de 20 mil dólares não são comparáveis em nível de renda. O valor líquido de salário retido na fonte não equivale à obrigação legal final.

**Teste central CN/HK/PF**: veja também `v5-cn-hk-pf.json` e o relatório transfronteiriço v5; é preciso isolar o saldo simulado da conta, os recursos que o usuário realmente possui e os valores em moedas diferentes; a natureza da renda transfronteiriça e a tributação real não foram determinadas.

**Instrução de código**: `wealth_v5.py run --input examples/v5-<cidade>.json --assumptions examples/v5-scenarios-<moeda>.json --format md`.
