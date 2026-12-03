# Wealth Planner Skill v5.3 — relatório de testes offline e de diferenças arquiteturais

**Data:** 2026-10-12. **Versão:** v5.3.0, Developer Preview. **Linha de base original:** `docs/BASELINE_ORIGINAL_v0.4.md`, SHA256 `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`. **Revisão de origem:** inspecionado o commit `074960da584a043b0be9c5a2e6c31c76fb0aa487` da branch main do GitHub `bojing951-hash/wealth-planner-skills` (v5.2; permissão de leitura do repositório). O README personalizado atual do GitHub não foi sobrescrito pelo patch incremental.

## Execução real (não promessas)

| Portão | Método executado | Resultado real | O que comprova / o que não comprova |
|---|---|---|---|
| Imutabilidade da linha de base | SHA256 do plano original v0.4 exato | **PASS**: SHA inalterado | Os requisitos originais foram preservados; não comprova a conclusão das funcionalidades de negócio |
| Estrutura de 10 domínios e 12 estados | `python tools/check_architecture.py --strict` | **PASS**, D01–D10 10/10, estados 12/12 | Apenas estrutura e links de texto, não a qualidade da orientação profissional |
| Testes antigos da Skill | `python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q` | **PASS 46/46** | Regressão da matemática original e da pré-checagem regional de evidências |
| Testes do repositório (incluindo os novos da v5.3) | `python -m unittest discover -s tests -p 'test_*.py' -q` | **PASS 164/164** | Testes antigos de versão e memória, mais **26 novas** validações de planejamento profissional |
| **Total de testes unitários** | As duas suítes acima | **PASS 210/210** | Não é uma consulta real ao vivo no Codex/Claude |
| Qualidade do plano profissional de exemplo | `plan_quality.py --input .../v5.3-consultation-shenzhen-SYNTHETIC.json` | **PASS** | Contrato estrutural e aritmético limitado, não é evidência de adequação financeira |
| Simulação genérica fraca | `plan_quality.py --input .../v5.3-generic-failure-SYNTHETIC.json` | **FALHA ESPERADA** | O validador detecta a simulação genérica intencionalmente incompleta; não é um teste A/B cego com o mesmo modelo |
| Matemática da meta com reserva primeiro | `consultation_math.py --input .../v5.3-shenzhen-math-input-SYNTHETIC.json` | **PASS** | No cenário hipotético em CNY: caixa protegido de 48 mil, capital de longo prazo inicial de 52 mil, saldo mensal de 9 mil; com retorno fixo de 5%, a meta mensal é 13.767,61 e a diferença, 4.767,61; não são previsões |
| Cinco casos financeiros fictícios herdados | `wealth_v5.py run` opcional para Shenzhen, Xangai, Nova York, Chicago e PF transfronteiriça | **PASS 5/5** | Análise de entrada e matemática de cenário condicional, não a legislação tributária de 2026 nem renda verificada |
| Compilação do código | `python -m compileall` | **PASS** | Sintaxe e importações no ambiente testado |
| Esquema JSON | `jsonschema.Draft202012Validator.check_schema` e caso sintético válido | **PASS** no ambiente local de desenvolvimento | Verificação de esquema de terceiros; não é exigida para usar a Skill independente |
| Pasta independente da Skill instalada em um cliente real | Extração local do ZIP + verificação de portabilidade do CLI | **PASS** (CLI local); **HOST CLIENTE NOT_TESTED** | A matemática da pasta independente funciona; não comprova a seleção real de ferramentas pelo host nem a avaliação da resposta |
| GitHub Actions no patch da v5.3 | Execução real no GitHub | **NOT_TESTED**; patch não enviado | Os comandos de CI locais foram executados; o main público não mudou |
| Ponta a ponta completa do plano no Codex / Claude Code reais | Execução manual no cliente com pesquisa oficial e autorizações | **NOT_TESTED** | O usuário relata que a Skill anterior tinha funcionalidade básica; não há teste datado desta nova versão |
| Comparação cega com a mesma modelo, Skill ligada e desligada | Protocolo em `tests/skill_vs_baseline/README.md` | **NOT_RUN** | Não se pode afirmar nenhuma vantagem mensurável sobre a IA sem a Skill |
| Adequação ao cliente, lei tributária exata, calibração do modelo de investimento | Validação independente por profissionais qualificados e análise de mercado | **NOT_TESTED** | A v5.3 não afirma oferecer consultoria profissional licenciada nem probabilidades calibradas |

## Resumo das diferenças em relação à arquitetura original

- **Preservados** D01–D10, os nomes e a ordem exata dos estados, o host como executor da Skill, o portão de verificação de fontes primárias de lei, as salvaguardas de moeda, câmbio e PF, as permissões L1/L2 de privacidade e L3 sem negociações, transferências ou declarações autônomas.
- **Reforçados** D01 (coleta de dados de alto valor), D03 (conciliação e caixa protegido), D04 (viabilidade de metas com prazo), D09 (hierarquia de causa raiz, opções e ações), D10 (protocolo de revisão e de status), e D08 apenas com verificação aritmética de reserva primeiro.
- **Adiado por decisão de projeto:** D07 com personalização profunda de carteira e de produtos de investimento, imposto certificado local, previsões macro por moeda, e parecer de especialista em aposentadoria e em direito.
- **Bloqueio externo conhecido:** o `MANIFEST.sha256` atual do GitHub está desatualizado em relação ao README editado depois e ao README chinês excluído. O novo `tools/manifest.py` oferece reconstrução e verificação; é preciso executar `--write` no checkout real do GitHub após aplicar o patch e fazer commit do manifesto regenerado. **Nunca sobrescrever o README do produto no GitHub a partir de um ZIP antigo.**
- **Nenhuma deriva de arquitetura foi encontrada na auditoria estrutural**; continuam existindo dez domínios parcialmente implementados e muitas lacunas do mundo real. Uma guarda estática não consegue estabelecer que o processo decisório alcance a melhoria profissional desejada.

## Avaliação de qualidade da entrega

**APROVADO para a implementação local em Developer Preview e para o contrato de plano profissional sintético; NÃO APROVADO para certificação em host real ou de melhoria de resultado.** O valor real para o usuário precisa ser testado com cenários idênticos, com a Skill ligada e desligada, no mesmo modelo e ambiente de execução, com avaliadores cegos e auditoria da matemática, da descoberta de problemas relevantes, da viabilidade das ações e dos riscos tributários e de privacidade. Registre essas evidências antes de divulgar qualquer desempenho de "nível de planejador profissional".

Mapeamento completo dos dez domínios e dos doze estados: [`ARCHITECTURE_ALIGNMENT_v5.3.0.md`](ARCHITECTURE_ALIGNMENT_v5.3.0.md).
