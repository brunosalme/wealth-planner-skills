# Atualização da v5.4 da `main` do GitHub para a candidata local v5.6

1. **Compare primeiro o commit atual da `main` remota.** Ao preparar este pacote, a `main` do GitHub estava em `ae0f043f0e19ef49c8915fd2a53e324d10561245`, com `SKILL.md` na versão v5.4.0. Se isso tiver mudado, faça primeiro a mesclagem das diferenças reais de código, sem sobrescrever às cegas.
2. A v5.6 foi desenvolvida **a partir da candidata v5.5 ainda não enviada**. Portanto, ao atualizar a partir da v5.4 da `main` do GitHub, é preciso incluir ao mesmo tempo a correção de atribuição de recursos da v5.5 e o Master Plan da v5.6; não basta copiar apenas o `SKILL.md` mais recente.
3. Recomenda-se descompactar este repositório completo em uma branch separada, preservar o `README.md` de página inicial do produto personalizado pelo usuário no GitHub e atualizar a versão e a entrada do Master Plan nele; não substitua o README técnico pelo README da página inicial do produto, a menos que você decida fazê-lo.
4. Para instalar no Codex/Claude Code, basta a pasta inteira `skills/personal-finance-planner`, e não o repositório inteiro do GitHub. A versão de `SKILL.md` executada deve ser a que o host realmente carregou; não deduza a versão a partir do README.
5. Execute no checkout real do Git:

```bash
python tools/check_architecture.py --strict
python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q
python -m unittest discover -s tests -p 'test_*.py' -q
python tools/manifest.py --write
python tools/manifest.py --verify
```

6. Revise o diff e a lista de arquivos de segurança; inclua apenas as normas, os scripts, os modelos e os **casos sintéticos**; não inclua informações de conta, chaves, memória privada nem relatórios financeiros reais de clientes. Abra primeiro um PR e preencha as diferenças de aceitação de `docs/ARCHITECTURE_ALIGNMENT_v5.6.0.md`.
7. Os materiais locais não são fatos financeiros ou jurídicos em tempo real; o trabalho não foi enviado automaticamente ao GitHub em nome do usuário, e não houve E2E de rede real no Codex/Claude Code.
