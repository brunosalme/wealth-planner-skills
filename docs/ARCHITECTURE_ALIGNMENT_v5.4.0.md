# Wealth Planner v5.4.0 — alinhamento com a arquitetura original v0.4

**Original imutável:** `docs/BASELINE_ORIGINAL_v0.4.md`, SHA256 `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`. **Tipo de projeto:** Skill-First; o host executa a pesquisa, os cálculos e as tarefas com arquivos. Esta liberação não implanta um novo Agente, integração externa nem agendador autônomo. A comparação em nível de código-fonte não é uma certificação de conselho.

## Os dez domínios profissionais originais (todos mantidos)

| Original | Evidência de implementação na v5.4 | Estado | O que ainda falta |
|---|---|---|---|
| D01 Perfil / qualidade dos dados | Diagnóstico da v5.3 e cartões de comportamento datados e específicos do usuário da v5.4 | PARCIAL / mantido | Titularidade real das contas, balanço patrimonial completo verificado |
| D02 Jurisdição / conformidade | Portões jurídicos existentes mantidos; sem eficiência tributária fictícia | PARCIAL / mantido | Cálculo tributário regional e anual validado; consultoria licenciada |
| D03 Fluxo de caixa | `workflows/value-and-behavior.md`; `scripts/value_math.py`: novo caixa retido versus transferências | PARCIAL / melhorado | Conciliação bancária, principal de dívidas e verificação de impostos |
| D04 Ciclo de vida / metas | Mudança de meta medida, condições de liquidez e bem-estar, opção de não mudar | PARCIAL / melhorado | Previdência, seguros, família, passivos de herança |
| D05 Economia / evidências | Fluxo existente de fontes primárias e de conflitos; `references/value-attribution-method.md` | PARCIAL / mantido | Avaliação formal de qualidade da literatura e de evidência causal |
| D06 Macro de longo prazo | Premissas hipotéticas idênticas de investimento, caixa e inflação para a contrafactual | PARCIAL / mantido | Premissas de ativos de longo prazo calibradas e E2E de busca pelo host |
| D07 Política de investimento | Política existente e portões rígidos; exposição crescente ao mercado sinalizada | PARCIAL / adiado | Seleção de investimentos legal por país e otimizador de impostos e custos |
| D08 Matemática / risco | `value_math.py`: comparação caixa + investimentos, portão de reserva, sem dupla contagem, inflação | PARCIAL / melhorado | Modelo de estresse conjunto, distribuições de perda de ativos, calibração de mercado |
| D09 Decisão / execução | Cartão obrigatório comportamento → mecanismo → valor → comprovação; `value_quality.py` | PARCIAL / melhorado | Teste de qualidade independente no host e adequação do conselho |
| D10 Auditoria / monitoramento | Revisão de diferença entre dois estados datados, nunca causal; memória opcional da v5.2 não alterada | PARCIAL / melhorado | Acompanhamento real, avaliação causal, E2E no host e segurança do sistema operacional |

**Retenção:** D01–D10 = **10/10 inalterados**, sem um décimo primeiro domínio novo; nenhum declarado COMPLETO.

## Fluxo original dos doze estados (ordem e IDs inalterados)

| Estado | Responsabilidade de execução / contribuição da v5.4 |
|---|---|
| INTAKE | O host estabelece fatos, meta e escopo do usuário; modo de valor apenas para planos substantivos |
| CAPABILITY_CHECK | O host verifica as próprias ferramentas reais; calculadoras incluídas são opcionais |
| FACT_VERIFICATION | O host distingue dinheiro próprio de saldo simulado da PF; linhas de base de comportamento datadas |
| JURISDICTION_GATE | Portão existente de lei primária e ano-base mantido; benefício tributário desconhecido bloqueado |
| HOUSEHOLD_SOLVENCY | Verificação da reserva necessária, do caixa líquido real e da contribuição viável |
| GOAL_AND_LIFECYCLE | Meta pessoal, prazo, bem-estar e restrições de custo de oportunidade |
| EVIDENCE_RESEARCH | Mecanismos comportamentais distinguidos de efeitos individuais comprovados |
| MACRO_SCENARIOS | Comparar alternativas com **mesmos** retornos de investimento e de caixa e mesma inflação premissa |
| CANDIDATE_PLANS | Comparar o status quo e ≥1 alternativa significativa; não fabricar mudança |
| DETERMINISTIC_AND_STOCHASTIC_VALIDATION | Host ou matemática opcional: novo principal retido versus crescimento hipotético/realocação |
| POLICY_CHECK | Proteger reserva e titularidade; sem imposto inventado; sem "novo patrimônio" por transferência interna |
| EXPLAIN_AND_MONITOR | Projetado versus executado versus observado; cartão de valor e métricas de revisão; sem tarefas automáticas em segundo plano |

**Retenção:** 12/12 estados, sequência e fronteiras de responsabilidade inalterados. Perguntas pontuais podem usar um subconjunto, conforme permite a linha de base original.

## Implementação versus desvios

**PRESERVADO:** Skill-First; dez domínios e doze estados originais; hash da linha de base original protegido; L0 leitura pública / L1 leitura privada / L2 gravação privada específica e consentida / L3 sem operações automáticas de dinheiro ou impostos; saldos da PF não são de propriedade do usuário; moedas separadas; leis exigem fonte oficial vigente; Monte Carlo sem calibração não é probabilidade real; memória DESLIGADA por padrão.

**NOVO:** disciplina de valor para planos completos no `SKILL.md`; fluxo de valor e registro de evidências; scripts opcionais **apenas da biblioteca padrão** de contrafactual pareada e de mudança observada; portão de qualidade de cartão de valor; exemplos sintéticos positivos e negativos e testes de regressão. A intervenção pode ser **manter a estratégia atual**.

**Nenhum novo desvio arquitetural detectado:** o Python opcional faz aritmética e validação, não orquestração de LLM nem substituição do host. **Risco:** o protocolo ainda pode ser executado de forma superficial por um host real; os resultados com clientes e o valor causal não foram validados. Melhorias numéricas modeladas NÃO são riqueza realizada.

**Lacunas originais explícitas remanescentes:** subregimes tributários e jurídicos reais por país, previdência/seguros/herança validados, adequação de carteira, calibração observada dos retornos macro, conciliação de contas pessoais, comportamento sustentado do cliente, autorização e carga de ponta a ponta no host, segurança de memória privada entre hosts, avaliação do benefício causal. Todas permanecem PARCIAIS ou NOT_TESTED.

## Evidências de liberação e portões

- Hash original exato: confira de novo com `sha256sum docs/BASELINE_ORIGINAL_v0.4.md`.
- `python tools/check_architecture.py --strict`: confirma 10/12 e os novos recursos do protocolo de valor; verificação estática **apenas**.
- Testes unitários e de fumaça sintética: veja `docs/TEST_REPORT_v5.4.md` (não preencha 'PASS' antes de os comandos terem sido executados).
- Teste E2E real no Codex/Claude Code e A/B cego **Skill ON/OFF**: **NOT_TESTED / NOT_RUN**; veja `tests/skill_vs_baseline/MEASURE_VALUE_v5.4.md`.
- Sincronização com o GitHub: gerar patches sem substituir o README personalizado do produto; regenerar `MANIFEST.sha256` no checkout real; a gravação no GitHub **não** foi realizada aqui.

**Conclusão:** está em conformidade com o escopo do original v0.4, acrescenta padrões mensuráveis de decisão de planejamento financeiro, mas não comprova que ele gera riqueza para o cliente nem que supera um host não especializado em um teste cego.
