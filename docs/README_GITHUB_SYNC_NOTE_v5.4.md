# Nota de sincronização com o GitHub v5.4 — IMPORTANTE

**Repositório remoto:** `bojing951-hash/wealth-planner-skills`; a última branch padrão `main` observada tinha a v5.2 em 2026-10-12. O README do produto do usuário foi editado diretamente no GitHub e **deve ser preservado**. O ZIP com o código-fonte completo contém um snapshot reproduzível, mas pode diferir da documentação personalizada no remoto. Não substitua a árvore inteira do remoto.

**Sincronização recomendada:** em um checkout novo, verifique a versão em `skills/personal-finance-planner/SKILL.md`. Se for a v5.2, aplique primeiro o `v5.2_to_v5.3.patch` existente e depois o `v5.3_to_v5.4.patch` (incluídos no pacote de patches). Se já for a v5.3, aplique apenas o segundo patch. Pare e inspecione os diffs se a branch tiver alterações independentes adicionais. Nenhum dos dois patches modifica o `README.md` da raiz do repositório, o `README.zh-CN.md` nem o `docs/DEVELOPMENT.md`.

Depois de aplicar: execute `python tools/manifest.py --write` no checkout real; `python tools/check_architecture.py --strict`; rode as duas suítes de testes unitários e os casos de fumaça; inspecione e faça commit do MANIFEST regenerado. Se um patch não se aplicar limpamente, pare em vez de forçar ou sobrescrever as alterações dos usuários.

**Situação de escrita no GitHub:** a conexão atual da ferramenta tem permissões somente de leitura (`push=false`); este trabalho não foi enviado por este ambiente. Atualizar o GitHub exige um fluxo autorizado pelo usuário ou por sua estação de trabalho.

Apenas casos JSON sintéticos nos exemplos e testes públicos. O cofre de memória financeira privada e as chaves nunca devem ser copiados para o Git.
