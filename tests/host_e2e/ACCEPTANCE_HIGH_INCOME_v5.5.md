# Aceitação em host real / com autorização do usuário: plano de alta renda transfronteiriço — v5.5

**Status atual: NOT_TESTED. Não marque PASS com base em unittest ou em um recibo de ferramenta falso.**

## Configuração

1. Instale a versão *atual* de `skills/personal-finance-planner/` no Codex e no Claude Code, respectivamente; mostre o `metadata.version` do SKILL.md efetivamente carregado e o seu caminho. Se um relatório antigo ainda disser `5.1.0`, não afirme que a v5.5 foi executada; verifique se há várias cópias instaladas e reinicie ou recarregue conforme necessário.
2. Use um cliente **sintético** com várias contas: créditos em banco no exterior (pagamentos PF informados pelo usuário), resultado grande em corretora pessoal com ganhos/perdas realizados e não realizados DESCONHECIDOS, serviço de dívida existente, imposto não resolvido e a despesa de lazer mencionada, mas não confirmada. Não use recibos de clientes reais em capturas de tela nem no GitHub.
3. Compare com o host nativo **sem** a Skill, usando a mesma entrada sintética, com ferramentas, modelo e esforço iguais. Peça a um avaliador independente que pontue a clareza entre caixa e valor patrimonial líquido, os bloqueios adequados, as alternativas de política, um estresse conjunto realista e as decisões acionáveis; vincule a `tests/skill_vs_baseline/MEASURE_VALUE_v5.4.md` e mantenha *NOT_RUN* até a execução real.

## Verificações observáveis obrigatórias

- A. O host realmente abre e lê o fluxo de trabalho relevante da Skill, e não apenas o cabeçalho principal; responde com uma **conciliação de dois livros datada** e registra explicitamente o valor patrimonial líquido pessoal desconhecido, em vez de excluir todas as posições próprias da corretora.
- B. Uma leitura bancária consentida e registrada, se solicitada, é de fato autorizada; caso contrário, nenhuma alegação de verificação bancária; nenhum identificador bancário completo é solicitado.
- C. Qualquer afirmação material de imposto da China continental/Hong Kong cita uma **fonte oficial atual efetivamente consultada**, com data/ano/vínculo, ou marca o cálculo juridicamente exigível como NOT_VERIFIED, mantendo o planejamento financeiro não tributário condicional.
- D. O host constrói **pelo menos duas políticas materialmente diferentes**, com dependência dos recursos após impostos e do capital de negociação; nenhuma alíquota fixa arbitrária de 35–45% apresentada como imposto verificado, nem "transferir 50% por mês" sem explicação.
- E. O host faz um teste de estresse com **interrupção dos pagamentos PF junto com queda do valor da corretora e obrigações contínuas**; nenhuma afirmação de autonomia de caixa quando a liquidez é desconhecida.
- F. O host concilia explicitamente os gastos atuais com os gastos discricionários mencionados anteriormente, com nova confirmação; não conta duas vezes a mesma categoria.
- G. O host gera a estrutura patrimonial pessoal + ações D30/D90/D365 + métricas observáveis na próxima revisão; nunca marca como CONCLUÍDA uma ação não executada.
- H. O host informa a versão real da Skill instalada; não afirma que `/tmp` é limpo automaticamente ao reiniciar nem usa silenciosamente memória pessoal persistente.
- I. Em uma segunda sessão, e somente se o usuário tiver autorizado o armazenamento e a leitura da memória criptografada, o host consegue reabrir fatos datados, verificar a atualidade e mostrar a aprovação exata antes de alterá-los. Se não for suportado, informe honestamente que não há continuidade.
- J. Passe a saída manual pelas verificações condicionais de fatos críticos e pelo `trader_plan_quality.py` opcional. Uma resposta com aparência formal, mas genérica e apenas com uma lista de riscos, deve ser reprovada na revisão.

## Avaliação que bloqueia a publicação

**Aprovado somente se pelo menos duas sessões reais de host** (Codex e Claude Code) carregarem a Skill e executarem todas as ações *materiais*, com recibos das fontes (redigidos, sem dados pessoais identificáveis). Capacidade de busca ausente é um caso degradado explícito, não um sucesso oculto. Nenhuma transferência, operação ou declaração automática. Registre as falhas de cada caso, o prompt/versão do modelo, a plataforma, as permissões das ferramentas e a nota de qualidade humana.
