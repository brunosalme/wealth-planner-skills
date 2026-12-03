# Wealth Planner Skill 5.6.1 — comparação com a linha de base ORIGINAL v0.4 e auditoria de diferenças

**Esta é uma versão corretiva de Developer Preview, não uma nova arquitetura.** Fonte original imutável: `docs/BASELINE_ORIGINAL_v0.4.md`, SHA256 `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`. Baseada no commit `f7d64e24c5ef77bc4752e707c12523659a13e811` da `main` do GitHub; este patch local **NÃO foi enviado**. O pacote-fonte usado nos testes locais tinha um *README do produto* mais antigo; por isso, aplique o patch ao repositório real sem sobrescrever o README atual e regenere o `MANIFEST.sha256` ali.

**Contrato preservado:** o host Codex/Claude Code executa o raciocínio, a busca autorizada, as ferramentas de código e arquivos e o relatório final. A Skill fornece métodos profissionais, portões de evidência e qualidade e auxiliares determinísticos opcionais. As leituras L1 de dados do usuário exigem consentimento; as gravações L2 na memória exigem aprovação exata e atual; as negociações, transferências e declarações de impostos autônomas de L3 são proibidas. Nenhum novo agente, back-end ou operação em conta financeira real foi introduzido.

## A. Comparação domínio a domínio (D01–D10)

| ID | Responsabilidade original v0.4 | Implementação e evidência reais deste patch | Estado | Lacuna material restante e próxima verificação |
|---|---|---|---|---|
| D01 | Perfil, titularidade de ativos, origem e atualidade dos dados | `master_plan_quality.py` agora verifica o esquema aninhado e impede `RECONCILED` quando saldos pessoais ou passivos estão desconhecidos; exige `reconciliation_reference` explícito para declarar completude | **PARCIAL / melhorado** | Uma referência de fonte não equivale à verificação de documentos bancários; o host precisa confirmar o inventário completo com fontes autorizadas. |
| D02 | Legalidade jurídica e tributária, ano-base | Nenhuma nova lei ou fórmula tributária; imposto desconhecido continua sendo bloqueio para o valor investível exato | **PARCIAL / mantido** | A legislação local precisa ser obtida e interpretada por profissional qualificado quando for material. |
| D03 | Fluxo de caixa, dívidas, reservas e recursos investíveis | Mantém a conciliação de caixa/PF/corretora da v5.5 e a consistência de finalidade dos recursos da v5.6; rejeita entradas monetárias inválidas em todo o esquema | **PARCIAL / guarda reforçada** | Sem conciliação de contas em tempo real, sem amortização de dívida e sem cálculo real de reserva tributária. |
| D04 | Metas de ciclo de vida e passivos futuros | Campos de meta com valor, prioridade, moeda, data e enumeração real/nominal são agora exigidos no JSON completo do plano | **PARCIAL / guarda reforçada** | Sem atuária completa da vida familiar e sem modelo de previdência crível. |
| D05 | Economia, evidência empírica e teorias conflitantes | Fluxo de evidências existente sem alterações; nenhuma pesquisa fabricada | **PARCIAL / mantido** | A decisão sobre a literatura acadêmica depende da busca pelo host e de especialistas no assunto. |
| D06 | Variáveis macro lentas, inflação e estresse de longo prazo | Disciplina macro existente mantida sem alterações | **PARCIAL / mantido** | Não há expectativas de mercado de capitais calibradas e compatíveis com a moeda. |
| D07 | Política de investimento, elegibilidade e custos | Política existente, com foco primeiro na finalidade dos recursos, mantida; nenhuma função de recomendação de produto específico foi adicionada | **PARCIAL / mantido** | Adequação ao perfil, políticas de investimento locais após impostos e seleção de ETFs continuam pendentes. |
| D08 | Matemática reproduzível, cenários e risco de perda | Esquema do Plano Mestre aplicado com verificações da biblioteca padrão, mesmo sem `jsonschema`; tipos, campos, valores e datas inválidos são rejeitados | **PARCIAL / melhorado** | A guarda de esquema não garante calibração econométrica, projeções de caixa corretas nem adequação financeira real. |
| D09 | Decisões condicionais, aprovações e responsabilidade pela execução | Planos `USER_APPROVED` exigem `plan_approval_reference` explícito; sinalizadores de validação ausentes ou contraditórios são rejeitados | **PARCIAL / melhorado** | O texto da referência não é autenticação; somente a conversa e a aprovação reais entre host e usuário podem autorizar. |
| D10 | Auditoria, memória, fonte e revisão | Acrescenta regressão repetível de erros, procedimento controlado de aceitação em host real e kit de pontuação comparativa cega | **PARCIAL / ferramental melhorado** | Não há superioridade de modelo observada de forma independente, nem E2E real de Codex/Claude, nem segurança de memória em nível de produção, nem monitoramento automático. |

**Conclusão:** 10/10 domínios mantidos; NENHUM declarado COMPLETO de forma nova; nenhuma exclusão ou rebaixamento. O patch reforça a verificação da v5.6 sem certificar falsamente a correção profissional.

## B. Os 12 estados originais — responsável, contribuição e contingência

| Estado | Responsável original e resultado esperado | Validação/contingência na v5.6.1 |
|---|---|---|
| `INTAKE` | HOST classifica o escopo do planejamento e os fatos privados | Igual; sem acesso a contas dirigido pela Skill. |
| `CAPABILITY_CHECK` | HOST descobre a busca, os arquivos, o Python e a memória reais | Igual; ferramentas reais não são empacotadas; E2E Codex/Claude = NOT_TESTED. |
| `FACT_VERIFICATION` | HOST separa valores informados de valores verificados | Esquema mais rigoroso e veracidade da conciliação reforçada; alegações inválidas são bloqueadas. |
| `JURISDICTION_GATE` | HOST pesquisa a lei e o ano aplicáveis | Lei não verificada continua marcada explicitamente como NOT_VERIFIED; o código não infere tributação. |
| `HOUSEHOLD_SOLVENCY` | HOST verifica gastos, dívidas e reservas | Valores de dívida desconhecidos impedem uma declaração conciliada. |
| `GOAL_AND_LIFECYCLE` | HOST identifica metas com datas, moedas e dependências | Esquema aninhado de metas verificado com rigor; fatos incompletos permanecem condicionais. |
| `EVIDENCE_RESEARCH` | HOST busca teorias e fontes jurídicas confiáveis | Mantido; nenhuma nova afirmação comprovada por fonte. |
| `MACRO_SCENARIOS` | HOST escolhe premissas materiais de variáveis lentas | Mantido; não é possível alegar previsões calibradas. |
| `CANDIDATE_PLANS` | HOST desenvolve a linha de base e as alternativas | Verificação existente do status quo mantida; revisada pelo portão de qualidade do plano. |
| `DETERMINISTIC_AND_STOCHASTIC_VALIDATION` | HOST executa aritmética auditável quando for material | Portão estático de esquema e de plano mais confiável; calibração probabilística ausente. |
| `POLICY_CHECK` | HOST verifica a segurança jurídica, a titularidade e as permissões | Portão de conciliação e de referência de aprovação acrescentado; o consentimento do usuário continua externo. |
| `EXPLAIN_AND_MONITOR` | HOST apresenta o plano, os acompanhamentos e as versões auditáveis | Protocolo de pontuação cega humana acrescentado; sem acompanhamento sem supervisão. |

**Resultado: os 12 estados originais foram preservados, na ordem. Não há estado de tarefa substituto, nem autoridade L3, nem novo controlador.**

## C. Regressão negativa e limites das alegações

- Falha anterior: `balance_sheet.net_worth_status='APPROVED_BY_MODEL'` ou `fact_basis.asset_completeness='SURE'` passavam pelo verificador estático. O novo portão de esquema obrigatório rejeita ambos.
- Falha anterior: `asset_completeness='RECONCILED'` passava mesmo com patrimônio líquido da corretora e saldos de financiamento de veículo desconhecidos. O novo portão de consistência rejeita.
- Falha anterior: um plano podia declarar `USER_APPROVED` sem nenhum registro de aprovação. O novo verificador exige uma referência, mas **não consegue verificar que o usuário aprovou**.
- Os novos campos do esquema são **opcionais** para documentos DRAFT/CONDITIONAL da v5.6.0 existentes; `schema_version` continua `5.6.0`, enquanto o pacote da Skill passa a ser `5.6.1`.
- Todo auxiliar opcional continua sendo um *verificador estático*. Passar nas verificações NÃO comprova a titularidade dos ativos do cliente, a legalidade tributária, a adequação profissional nem melhoria real.

## D. Testado e não testado

**Verificado no build local:** hash da linha de base, verificações de arquitetura, regressões existentes, novos testes negativos da v5.6.1, a fumaça existente com os cinco cenários sintéticos, os exemplos positivos e negativos do Plano Mestre, a resolução de recursos da Skill em pacote independente, a CLI de pontuação cega sintética, a sintaxe Python e o manifesto de conteúdo do **arquivo local**. Contagem e detalhes: `docs/TEST_REPORT_v5.6.1.md`.

**NÃO TESTADO / NÃO EXECUTADO:** E2E autenticado no host Codex, E2E no Claude Code, A/B controlado e independente entre Skill e sem Skill com o mesmo modelo, ferramenta, tempo e cenário, revisão de planejador licenciado, qualquer conta real de cliente em corretora, banco ou plataforma tributária, ACLs de produção em Windows/macOS e monitoramento contínuo automático. A pontuação sintética incluída nunca deve ser apresentada como prova de eficácia.

**Exigência para publicação remota:** como a conexão com o GitHub é somente leitura aqui, use o overlay empacotado em um clone limpo do HEAD especificado, preserve o README personalizado remoto, execute `tools/manifest.py --write` e `--verify` **nesse checkout**, rode todos os testes locais e de CI, abra um PR e faça a revisão. Até que o PR seja mesclado e o sucesso do CI do GitHub seja verificado, a publicação remota está **NÃO PUBLICADA**.
