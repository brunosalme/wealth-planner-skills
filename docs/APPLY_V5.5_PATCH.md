# Como aplicar o patch incremental v5.5 no checkout REAL do GitHub

**Repositório:** `bojing951-hash/wealth-planner-skills`. **Fonte observada** no início do projeto: `main` HEAD `ae0f043f0e19ef49c8915fd2a53e324d10561245`, Skill `5.4.0` em 2026-10-12. Verifique o HEAD atual e revise com cuidado as modificações locais antes de aplicar. O ambiente de desenvolvimento não consegue gravar no repositório. **Não afirme que esta atualização foi publicada antes de fazer o commit e verificar o Actions.**

## Rota manual segura (Codex/Claude Code podem executar estes passos no repositório local)

1. `git clone https://github.com/bojing951-hash/wealth-planner-skills.git` (ou abra a pasta já clonada). Inspecione `git status`, `git branch --show-current` e a versão atual de `skills/personal-finance-planner/SKILL.md`. Se necessário, salve ou faça commit das edições locais separadamente.
2. Descompacte o **patch incremental** em um **diretório de preparação privado** e inspecione a lista de arquivos. Os caminhos são relativos à raiz do repositório. Ele **não inclui de propósito `README.md` nem `MANIFEST.sha256`**: mantenha inalterada a página inicial personalizada do produto no GitHub e calcule o manifesto somente após a cópia.
3. Copie os arquivos atualizados ou novos do patch para o repositório, preservando os diretórios relativos. Revise o diff antes de adicioná-lo ao stage. Verifique que `docs/BASELINE_ORIGINAL_v0.4.md` continua **INALTERADO** e que não está presente no patch.
4. No checkout real do repositório, execute exatamente:

   ```bash
   python tools/manifest.py --write
   python tools/manifest.py --verify
   python tools/check_architecture.py --strict
   python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q
   python -m unittest discover -s tests -p 'test_*.py' -q
   python skills/personal-finance-planner/scripts/trader_wealth_reconcile.py \
     --input skills/personal-finance-planner/examples/v5.5-crossborder-mixed-trader-SYNTHETIC.json
   ```

5. Execute o gate de qualidade sintético usando o JSON de conciliação para verificar o exemplo público que acompanha o patch. Confirme que o diff do Git se limita ao trabalho da v5.5: novos documentos/CI, metadados e o manifesto regenerado. **Nunca faça stage de `/tmp`, de JSON financeiro real de usuário, de chaves, de cofres ou de extratos.**
6. Crie uma branch de funcionalidade, faça o commit e abra um PR; acompanhe o CI e conclua a lista de verificação de alinhamento com a v0.4 original. Não diga "produção" nem "E2E real no host aprovado" apenas porque os testes unitários passaram.
7. Atualize separadamente as cópias **instaladas** da Skill no Codex e no Claude Code: a `main` do GitHub e os diretórios de Skill já instalados são coisas distintas. Verifique `metadata.version: "5.5.0"` na Skill efetivamente carregada antes de concluir que o comportamento mudou.

## Arquivos do patch

Novo fluxo de trabalho profissional + referência de contabilidade de ativos + validadores determinísticos opcionais e de revisão + casos sintéticos padronizados; modifica `SKILL.md`, o contrato da v0.4 original, as regras de decisão de consultoria/relatório, o CI e o CHANGELOG. Inclui a comparação por versão e o relatório de testes executados, **sem registros pessoais reais**.

**Escopo de autoridade:** os cálculos tributários/jurídicos e de investimento exigem consulta real, pelo host, às fontes primárias e dados específicos do usuário; a v5.5 não implementa lei tributária certificada nem recomendação de produtos de investimento.
