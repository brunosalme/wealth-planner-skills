# Portão de desenvolvimento/liberação não dispensável — comparação com a arquitetura ORIGINAL v0.4

**Este arquivo é normativo para toda alteração futura de desenvolvimento.** A fonte original é `docs/BASELINE_ORIGINAL_v0.4.md`, com SHA256 travado `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`.

## Etapas de conclusão (executar **depois** de programar, antes da entrega)

1. **Linha de base preservada:** compare o original v0.4 exato (hash) e evite alterar em silêncio as suas obrigações. Se os requisitos reais mudarem, publique uma emenda documentada, e não uma linha de base substituta.
2. **Auditoria domínio a domínio:** para D01–D10, marque `implemented`, `partial`, `workflow-only`, `missing` ou `blocked`; indique a evidência em arquivo e o *escopo restante*. A existência de um arquivo não equivale a conclusão comportamental.
3. **Auditoria dos doze estados:** para cada estado original, documente o responsável (host/skill/matemática/externo), o gatilho, a saída, as contingências e o portão. Uma tarefa específica do usuário pode pular deliberadamente estados não materiais; o fluxo canônico deve continuar coberto.
4. **Auditoria de papéis:** verifique se todas as pesquisas, decisões e chamadas de ferramentas comuns pertencem ao host; a Skill só fornece procedimentos e calculadoras determinísticas opcionais; não há Agente privado em segundo plano nem operações monetárias ou tributárias não autorizadas.
5. **Auditoria de fatos/evidências/tributação:** nenhuma afirmação jurídica sem citação apresentada como vigente; nenhum ativo simulado da PF tratado como ativo próprio; nenhuma mistura de moedas; nenhuma alegação de probabilidade calibrada a partir de Monte Carlo não calibrado. Valide os casos de exemplo de destaque.
6. **Execute a guarda estática:** `python tools/check_architecture.py --strict` (somente verificações de estrutura).
7. **Execute os testes:** `python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q` e `python -m unittest discover -s tests -p 'test_*.py' -q`; execute a fumaça offline das quatro cidades e do caso PF e registre os resultados. Qualquer falha bloqueia a liberação.
8. **E2E no host:** instale nos Codex e Claude Code reais, confirme o carregamento e o gatilho adequado, a chamada real de ferramenta para fontes oficiais e a contingência correta de incerteza. Sem uma sessão real de cliente, registre `NOT_TESTED` (não aprovado).
9. **Atualize a comparação:** crie `docs/ARCHITECTURE_ALIGNMENT_vX.Y.Z.md`, incluindo **exigência da linha de base original → implementação/evidência real → lacuna → risco → próxima etapa**; atualize a versão/estado em `docs/architecture_contract.json` e as notas de liberação. O usuário deve receber o relatório de alinhamento junto com o artefato.
10. **Verifique a portabilidade do ZIP e a privacidade:** a pasta independente da Skill deve conter todos os recursos vinculados; o artefato público contém apenas exemplos financeiros sintéticos, sem recibos, credenciais ou dados pessoais reais. Nenhum segredo em `.git` ou no arquivo de liberação.

## Bloqueio de liberação x escopo pendente

**Bloqueia a liberação:** hash da linha de base alterado, cobertura incompleta de domínios/estados, arquivos de instalação da Skill quebrados, violação da segurança L3, conclusões jurídicas inventadas, falha em testes offline obrigatórios, E2E relatado como aprovado quando não foi executado.

**Permitido como lacuna explícita de `Developer Preview`:** plugin tributário mundial incompleto, falta de conector ao vivo, calibração do modelo não concluída, ausência de leitura segura de contas, ausência de E2E entre clientes testado. Essas lacunas continuam **documentadas** e não podem ser apresentadas como capacidades concluídas.

## Modelo de tabela de alinhamento para desenvolvedores

| ID da linha de base | Exigência | Arquivos / execução observada | Nível de conclusão | Lacuna material | Correção / teste |
|---|---|---|---|---|---|
| D01 | ... | ... | ... | ... | ... |

Cada iteração acrescenta novas evidências; não reescreva retroativamente os resultados de testes antigos. A guarda de arquitetura verifica a presença de manifesto e de arquivos, **não a correção profissional**.

## Portões adicionais da v5.3 (consultoria financeira profissional)

11. Para uma tarefa de planejamento **completo**, verifique se o host foi orientado a ler `workflows/professional-consultation.md`; o entregável final deve conter um diagnóstico financeiro específico do cliente, causa/evidência, lacuna quantificada da meta com a reserva de emergência excluída, ≥2 alternativas diferenciadas e seus custos de oportunidade, sequência condicional recomendada, ações concretas de 30/90/365 dias e status de acompanhamento. Para tarefas mais restritas, não exija seções irrelevantes.
12. Execute `python skills/personal-finance-planner/scripts/plan_quality.py --input skills/personal-finance-planner/examples/v5.3-consultation-shenzhen-SYNTHETIC.json` e confirme que a resposta genérica simulada *falha*. Isso testa apenas o contrato de dados/relatório; não pode comprovar a qualidade do modelo com e sem Skill.
13. Execute `python tools/manifest.py --write` no **checkout real do GitHub** depois de integrar as alterações; inspecione a saída para excluir dados financeiros pessoais. Faça commit do `MANIFEST.sha256` atualizado e execute `python tools/manifest.py --verify` no CI. Não reutilize às cegas os hashes antigos do README da v5.2 em uma nova liberação.
14. Para afirmar uma melhoria empírica do produto, use o protocolo de **A/B cego** no mesmo host, nos Codex e Claude Code reais, descrito em `tests/skill_vs_baseline/README.md`. A menos que execuções cegas reais estejam documentadas, marque `NOT_RUN` e não afirme superioridade.
