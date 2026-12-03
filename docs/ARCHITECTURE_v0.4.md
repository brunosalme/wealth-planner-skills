# Wealth Planner Skill — arquitetura de implementação v0.4

Data: 2026-10-11. Este documento registra o que *existe no código*; não é um roteiro especulativo.

## Modelo em três camadas

```text
Agente HOST do Claude Code / Codex  [entende a solicitação, as permissões e as ferramentas do host]
                 |
          Skill SKILL.md         [fluxo de trabalho de entrevista/pesquisa/modelo/evidência]
                 |
          wealth_cli.py         [validação, roteamento e matemática condicional local, só biblioteca padrão]
                 |
       lib/wealth_core/
       profile.py               [contrato de dados rigoroso]
       capabilities.py          [validação das declarações de capacidade + estados conservadores]
       orchestration.py         [mapa de jurisdições + ações obrigatórias do host + recibos]
       finance.py               [instantâneo financeiro em Decimal com moedas isoladas]
       report.py                [saída explicável em linguagem humana]
       data/official_domains    [APENAS lista de domínios permitidos, não é a lei vigente]
```

## Fluxo de dados

```text
Pergunta do usuário + perfil privado (exemplo sintético como teste)
 -> analisa o perfil/esquema v0.4, fatos separados das premissas
 -> declara o manifesto de capacidades (offline é o padrão)
 -> deriva país/estado/cidade e contatos de banco/renda/ativos
 -> emite as ações necessárias [pesquisar a lei / macro / ler arquivos só quando solicitado]
 -> fluxo de caixa determinístico em contas separadas por moeda
 -> inspeciona recibos fornecidos externamente (opcional, apenas metadados)
 -> 12 status de etapas do fluxo + decisões bloqueadas + hashes de auditoria de fontes e valores
 -> o host converte em explicação ao usuário e chama ferramentas REAIS quando permitido
```

### Protocolo de transferência

`python scripts/wealth_cli.py plan --input X --capabilities Y --format json` retorna:

- `requested_host_actions[].{id,kind,requires,scope,state,fallback}`: o que um host com essas declarações deveria considerar fazer. **Isto não é execução.**
- `host_action_receipts.items[]`: metadados das fontes fornecidos pelo host, verificados quanto ao ID da ação, data, hash, correspondência aparente com domínio oficial e ano-base. O programa **NÃO** lê o conteúdo das fontes nem conclui sobre a aplicabilidade da lei.
- `financial_snapshot.currency_buckets`: fluxo de caixa pessoal condicional declarado, não patrimônio definitivo líquido de impostos.
- `blocked_decisions`: restrições fixas de segurança que não podem ser removidas apenas por uma citação ou por um manifesto de ferramentas.
- `audit`: IDs SHA256 para comparar entradas idênticas e capacidades declaradas entre execuções; sem armazenamento privado persistente.

### Por que o núcleo fica dentro da Skill

Copiar apenas o `SKILL.md` ou apenas `skills/personal-finance-planner/` deve preservar a execução portátil. Um pacote `wealth_core/` na raiz desapareceria quando um instalador da Skill buscasse apenas a subpasta da Skill. Por isso, o código canônico fica em `skills/personal-finance-planner/lib/wealth_core` na v0.4; um serviço futuro poderá importar ou publicar este pacote separadamente, com empacotamento adequado.

## Limites

A Skill NÃO é um agendador nem um Agente independente; não tem método de web/rede e não sabe quais ferramentas o Codex/Claude realmente possuem. O host precisa mapear as capacidades lógicas para chamadas de ferramentas reais e obter o consentimento e as saídas. O instantâneo financeiro inclui apenas valores realizados e líquidos já recebidos no banco, e não lucros simulados da PF ainda não transferidos. Se o imposto for desconhecido, a renda investível da conta fica não verificada. Unidades de moedas diferentes nunca são convertidas silenciosamente. Pagamentos de dívida são contados exatamente uma vez a partir dos passivos. Não há efeitos externos automáticos.

## Dependências das próximas versões

- v0.5: calculadoras de impostos, de folha de pagamento e específicas por jurisdição com vigência datada, interpretação autoritativa de evidências, fixtures de reprodução de fontes oficiais.
- v0.6: carteiras, previdência social/401(k) e pensões, livro-razão multimoeda com câmbio datado, correspondência de ativos e passivos por metas e revisão de herança e seguros.
- v0.7: modelos de mercado de capitais de longo prazo calibrados, cenários históricos, riscos de perda e de sequência e análise de sensibilidade.
- v0.8+: integrações privadas autorizadas com contas, persistência local/privada, agendamento controlado, avaliação de segurança e de conformidade.

## Aceitação manual em host real (ainda não feita)

Veja `tests/host_e2e/README.md`. O CI NÃO certifica a invocação real de Claude/Codex, as leis mais recentes nem o acesso à internet. Todas as capacidades externas do host são simuladas por manifestos de entrada nos testes unitários.
