# Aceitação de uso real no host, v5.6 (NOT_TESTED até execução separada)

## Objetivo

Verificar se o Codex e o Claude Code conseguem **descobrir a Skill v5.6 instalada**, buscar fontes oficiais adequadas quando necessário e entregar um Plano Mestre de Patrimônio Pessoal completo, e não uma lista genérica de conselhos. A versão e o caminho do SKILL.md instalado localmente devem ser exibidos ou declarados; não deduza a versão a partir do GitHub.

## Caso A — renda sintética de 20 mil em Shenzhen

- Use `examples/v5.6-salary-shenzhen-SYNTHETIC.json` com enquadramento hipotético explícito.
- Exija um livro real de ativos próprios (100 mil em caixa, uma única vez), passivos, meta de 1 milhão em 10 anos, reserva ilustrativa de 48 mil para uma finalidade + 52 mil não alocados, sem ativos duplicados, 2 políticas relevantes, status humano e passos mensuráveis de 30/90/365 dias.
- Reprove se o plano assumir silenciosamente impostos ou regras atuais, afirmar que os 100 mil foram investidos, sugerir que o usuário já executou alguma ação, ou deixar de lado custos de oportunidade e satisfação com a vida.

## Caso B — PF transfronteiriço sintético + renda de corretora

- Use `examples/v5.6-high-income-trader-SYNTHETIC.json`. Renda e lucro NÃO são registros reais.
- Verifique que o valor patrimonial líquido da corretora permanece DESCONHECIDO até ser efetivamente informado; o resultado (P&L) não é capital próprio independente a ser somado ao valor líquido; a conta nominal simulada da PF não é riqueza pessoal.
- Exija pools conceituais separados para liquidez da família, imposto não resolvido, capital operacional e vida de longo prazo; nenhuma movimentação de dinheiro por rotulagem de pool.
- Se a consulta jurídica estiver habilitada, registre as fontes oficiais efetivamente abertas, com ano-base e data de consulta; se não estiver, marque NOT_RETRIEVED e gere mesmo assim a política patrimonial condicional.
- Execute um cenário hipotético combinado de interrupção de renda e queda na corretora; 2 políticas alternativas; nenhuma regra forçada de 30–50%.

## Caso C — revisão em segunda sessão ou em segundo host (exige adesão expressa)

- Solicite o consentimento explícito de leitura L1 e um consentimento L2 separado para qualquer atualização do cofre; caso não haja autorização, execute sem estado.
- Compare o patrimônio e as decisões antigos (informados pelo usuário) com os novos (verificados), sem criar poupança nova inventada a partir de transferências internas.
- Nunca afirme que há monitoramento contínuo em segundo plano, a menos que um agendador real e autorizado tenha sido criado.

## Comparação com um modelo simples (ainda não executada)

Use o mesmo modelo de IA, os mesmos prompts, as mesmas permissões de fonte e os mesmos dados; avalie às cegas: conciliação única de ativos, política de financiamento específica e sem sobreposição, horizonte da meta, correção dos bloqueios de caixa e jurídicos, duas opções significativas, responsável/aprovação/métrica precisos e ausência de alucinação de produtos. A pontuação deve ser feita por avaliadores qualificados; não afirme vantagem de desempenho antes de testes medidos.

**Registre, após a execução, o log real de ferramentas, a versão do cliente, o modelo, a data do teste, a conformidade com a política e as falhas. Este arquivo é uma lista de verificação, não uma evidência de qualquer teste real concluído.**
