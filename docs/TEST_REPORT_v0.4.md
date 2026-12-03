# Wealth Planner Skill v0.4 — registro de aceitação local

Data: 2026-10-11. Versão de origem: herdou todos os documentos de conhecimento, a rota de pesquisa, o CLI antigo e os testes antigos da versão v0.3 (ZIP).

## Execução real (Python local, offline)

- Regressão da v0.3: 46/46 itens aprovados.
- Nova aceitação da v0.4: 27/27 itens aprovados.
- Total de 73 testes automatizados executados com aprovação (não são 73 verificações independentes de legislação tributária real).
- Cinco casos **fictícios** de PF (4 cidades e PF transfronteiriça) aprovados nas asserções de valores e de roteamento por jurisdição.
- Copiada apenas a pasta `skills/personal-finance-planner` para um diretório temporário isolado, o CLI continuou funcionando, o que confirma que ele não depende do pacote da raiz do repositório.
- Testes de permissão permitida/indisponível/exigindo aprovação, ausência de consentimento de privacidade, ano de fonte incompatível, falsificação de domínio, data futura e recibo duplicado aprovados.
- Frontmatter do `SKILL.md` analisado com sucesso como YAML local, nome conforme a especificação; os links para os arquivos de referência existem.

## Cálculos estritos para as entradas fictícias

| Usuário fictício | Moeda original | Valor líquido creditado **assumido** | Despesa mensal assumida | Saldo mensal condicional | Meta da regra de reserva de emergência |
|---|---|---:|---:|---:|---:|
| Shenzhen | CNY | 15.800 | 9.750 | 6.050 | 49.500 |
| Xangai | CNY | 15.700 | 11.950 | 3.750 | 62.700 |
| Nova York | USD | 12.800 | 7.150 | 5.650 | 35.700 |
| Chicago | USD | 13.700 | 5.500 | 8.200 | 26.400 |

Todos esses valores de renda, renda líquida creditada e aluguel são **dados de entrada simulados**, não conclusões que o motor da v0.4 tenha calculado com base nas leis tributárias da China ou dos EUA de 2026; a v0.4 deliberadamente não inclui um motor de alíquotas. A reserva de 6 meses é uma demonstração de regra, não uma proporção ótima com base científica.

Caso fictício de PF transfronteiriça: a declaração de recebimento de 10.000 USD ainda foi classificada como incerta do ponto de vista tributário; os 50.000 USD de saldo nominal da conta simulada da PF não entram nos ativos financeiros pessoais; despesas em CNY não são compensadas com receitas em USD sem uma taxa de câmbio com origem comprovada.

## Não concluído e que não pode ser apresentado como aprovado

- A instalação e as chamadas de ferramentas nos clientes reais Codex / Claude Code não foram concluídas de ponta a ponta, porque esses CLIs não estão instalados no ambiente atual; `tests/host_e2e` é uma lista manual de aceitação ainda por executar.
- Não houve busca em tempo real, interpretação nem verificação de todas as leis e tabelas fiscais atuais; a validação dos recibos fiscais faz apenas uma checagem de plausibilidade de metadados e de domínio.
- Não foram criados motores para 401(k) dos EUA, impostos e fundos estaduais e municipais americanos, nem contribuições e tributos de previdência e fundo habitacional chineses; isso está previsto para a v0.5.
- Não foram calculadas alocações reais de longo prazo, probabilidades de sucesso por Monte Carlo, recomendações de investimento nem negociação automática.
- Nenhum repositório GitHub foi criado nem houve envio remoto; nenhum dado financeiro real de usuário está envolvido.
