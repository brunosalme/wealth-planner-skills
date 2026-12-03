# Integração com Codex — Wealth Planner Skill v5.7 Developer Preview

Este repositório usa o contrato aberto `SKILL.md` de Agent Skills. O host Codex realiza **todo o raciocínio, as chamadas de ferramentas, o acesso a arquivos e a criação do relatório**. A Skill descreve apenas métodos profissionais e validadores Python opcionais e finitos. Não use o `host-queue` legado como etapa obrigatória de execução nem o trate como prova de que alguma ferramenta foi executada.

Instale o diretório **inteiro** `skills/personal-finance-planner/` em `~/.agents/skills/personal-finance-planner/` (ou em um diretório de Skill de projeto suportado pelo Codex). Verifique a sua versão do Codex e os caminhos de busca de Skills suportados.

Para um cenário completo, use exatamente esta invocação:

> Use `$personal-finance-planner` para atuar como assistente profissional de pesquisa em planejamento financeiro. Trate minhas informações como sintéticas, a menos que sejam verificadas. Diagnostique minhas restrições determinantes, quantifique a lacuna da meta financeira sem usar caixa de emergência, compare pelo menos duas alternativas acionáveis com custos e condições, e apresente um plano de 30/90/365 dias sob responsabilidade do usuário, com critérios de revisão explícitos. Inclua ressalvas sobre a legislação vigente e verifique a qualidade do relatório profissional antes de responder.

Leia `workflows/professional-consultation.md` depois de `SKILL.md` para planos completos e carregue sob demanda as referências de entrevista, diagnóstico e ações. Perguntas pontuais devem receber respostas pontuais.

Opcional, se houver Python disponível e permissão concedida:

```bash
python skills/personal-finance-planner/scripts/consultation_math.py --input <PRIVATE_HYPOTHETICAL_INPUT_JSON>
python skills/personal-finance-planner/scripts/plan_quality.py --input <PRIVATE_REPORT_JSON>
# Orçamento mensal em quatro contas da v5.7 (stdin mantém os valores privados fora do disco; saída 0/2/3 = OK-CONDITIONAL/DEFICIT/inválido):
python skills/personal-finance-planner/scripts/four_bucket_math.py plan --input -
```

Não grave dados financeiros reais no repositório público, não execute transações financeiras e não crie, leia nem escreva memória persistente sem permissão específica do usuário. A instalação de uma Skill não fornece automaticamente informações tributárias ou jurídicas atuais, citações de pesquisa nem previsões de retorno.

As consultas ao vivo completas no Codex e a comparação cega entre baseline e Skill continuam **NOT_TESTED** nesta versão do projeto; consulte `tests/host_e2e/ACCEPTANCE_CONSULTATION_v5.3.md`.
