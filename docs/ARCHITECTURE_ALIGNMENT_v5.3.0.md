# Wealth Planner Skill v5.3.0 — relatório de alinhamento e de diferenças em relação à arquitetura original v0.4

**Base (imutável):** `docs/BASELINE_ORIGINAL_v0.4.md`, SHA256 `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`.
**Repositório de referência:** `bojing951-hash/wealth-planner-skills`, commit `074960da584a043b0be9c5a2e6c31c76fb0aa487` da `main` (inspecionado em 2026-10-12). Base de origem: ZIP do repositório na v5.2; o SKILL.md e o blob da `main` e a base foram verificados como correspondentes à árvore atual do GitHub. O README do GitHub foi editado separadamente e **não** é modificado pelo patch incremental da v5.3. **O conector atual do GitHub é somente leitura**, portanto este relatório se refere a uma liberação local em forma de patch, e não à afirmação de que a `main` do GitHub foi atualizada.

**Liberação:** v5.2.0 → v5.3.0 Developer Preview. Escopo: **diagnóstico financeiro profissional + opções e implementação mensurável**, e não novas recomendações de produtos financeiros, calculadora tributária real, consultoria licenciada nem um novo Agente autônomo. O modo de plano completo é obrigatório quando apropriado; perguntas pontuais podem usar fluxos menores.

## A. Alinhamento com a arquitetura original — D01–D10

| Item original / mandato | Base da v5.2 | Evidência implementada na v5.3 | Estado | Lacuna material ou risco remanescente |
|---|---|---|---|---|
| **D01** perfil do cliente + qualidade dos dados | Categorias datadas: hipotético / informado pelo usuário / verificado; memória local mínima | `workflows/consultation-interview.md`: até cinco perguntas, priorizadas pelo impacto na decisão, com fatos com fonte e data; `professional-consultation.md` | **PARCIAL — reforçado** | Renda real, passivos, seguros, casamento e residência ainda exigem verificação pelo cliente ou por fonte autorizada; não há conciliação automática de contas |
| **D02** jurisdição/lei/tributação | Guia de identificação de jurisdição e de fontes oficiais | Mantido sem alterações; o fluxo profissional torna a identidade tributária um portão de decisão explícito | **PARCIAL — preservado** | Sem cálculos tributários regionais operacionais nem certificação de especialista; conclusões jurídicas precisas continuam bloqueadas quando a fonte é desconhecida |
| **D03** fluxo de caixa familiar / liquidez | Instantâneo financeiro condicional | `diagnosis-prioritization.md`, `consultation_math.py` opcional separa fundo de emergência e recursos de curto prazo; `plan_quality.py` concilia o fluxo de caixa | **PARCIAL — reforçado** | Imposto desconhecido bloqueia a investibilidade final; gastos reais e dívidas não conciliados de forma independente; matemática simplificada de moeda única |
| **D04** correspondência de ciclo de vida / metas | Regras de metas/passivos e matemática de cenários básica | Entrevista sobre eventos de vida e passivos de curto prazo; lacuna de contribuição para a meta e prazo alternativo no exemplo sintético | **PARCIAL — reforçado** | Previdência, seguros familiares, herança, educação e contas protegidas específicas de cada país continuam ausentes |
| **D05** divergências econômicas / de evidências | Grafo curado de teorias + fluxo de evidências | Mantido; mandato de que cada diagnóstico de consultoria referencie fatos observados e teoria real, e não citações de gurus ou certeza quantitativa inventada | **PARCIAL — preservado** | Sem metanálise sistemática da qualidade das fontes nem recuperação acadêmica real em teste de host |
| **D06** macro lenta de 10–30 anos | Estudo condicional de juros reais e inflação | Mantido; pesquisa macro só quando for provável que afete a política de 10–30 anos, e não notícias de negociação diária | **PARCIAL — preservado** | Premissas de mercado não estimadas/calibradas com bases reais; os retornos do exemplo são apenas entradas de cenário |
| **D07** política de investimento | Teoria de carteiras em nível alto, custos e riscos simples | **Deliberadamente não ampliado**; sem especificidade forçada de ETFs; a diferenciação do relatório trata de metas financeiras e decisões familiares | **PARCIAL — adiado por preferência do usuário** | Alocação após custos e impostos, seleção de fundos/produtos, elegibilidade local e declaração de política de investimento continuam como escopo futuro |
| **D08** simulações e risco | Álgebra de metas e Monte Carlo opcionais existentes | Novo `consultation_math.py` opcional, verificado contra constantes independentes; o validador estrutural garante rótulos de premissa e de lacuna | **PARCIAL — reforçado (apenas verificações matemáticas)** | Sem validação de modelo conjunto de cauda entre renda e mercado, sem calibração estocástica nem teste formal de adequação de investimento |
| **D09** decisão profissional e execução | Alternativas genéricas e portões rígidos | Método profissional de 6 fases em `professional-consultation.md`; `diagnosis-prioritization.md` com fichas de problema, ≥2 opções significativas e trade-offs; portão de rastreabilidade `plan_quality.py` | **PARCIAL — foco principal da v5.3** | Melhora da consultoria no Codex/Claude real frente ao host base não comprovada até o teste cego real com host; o julgamento não pode ser automatizado apenas por esquema |
| **D10** auditoria / revisão dinâmica | Memória criptografada opcional com controle de revisões | `action-and-followup.md`: status, responsável, prazo, comprovante e variação verdadeira entre previsto e realizado; fronteira explícita L1/L2 | **PARCIAL — reforçado** | Sem agendador recorrente real, E2E seguro entre clientes no sistema operacional, sincronização de contas nem auditoria independente de conformidade financeira |

**Contabilidade dos domínios: 10/10 preservados; 0/10 declarados totalmente implementados; 5 explicitamente reforçados (D01/D03/D04/D09/D10), a aritmética opcional de D08 reforçada, D07 adiado de propósito e os demais preservados.** A Skill continua a ser uma camada de instruções profissionais que depende do host para a execução externa; o Python opcional não tem LLM, rastreador de rede, executor de operações nem processo em segundo plano.

## B. Mapeamento exato dos doze estados (ordem inalterada)

| Estado original | Responsável | Comportamento e saída da consultoria na v5.3 | Limite de contingência / conclusão |
|---|---|---|---|
| `INTAKE` | Host | Esclarecer a decisão real e as informações ausentes de maior valor, por meio de entrevista adaptativa | ≤5 perguntas materiais; rótulo hipotético |
| `CAPABILITY_CHECK` | Host | Descobrir ferramentas e permissões; memória DESLIGADA sem consentimento | Sem leitura de conta ou fonte falsa |
| `FACT_VERIFICATION` | Host | Patrimônio próprio/realizado/bruto/líquido datado por moeda e registro de conflitos | Fatos desconhecidos continuam desconhecidos |
| `JURISDICTION_GATE` | Host + fontes oficiais | Identificam-se bloqueios de ano-base e de residência fiscal | Sem impostos ou elegibilidades inventados |
| `HOUSEHOLD_SOLVENCY` | Host + matemática opcional | Verificação prévia de reserva, dívidas e caixa de curto prazo; problemas críticos ordenados | Não recomendar uso arriscado de dinheiro em caso de insolvência |
| `GOAL_AND_LIFECYCLE` | Host | Momento do passivo, valor-alvo, data e lacuna da meta | Prazos irreais geram opções, não promessas |
| `EVIDENCE_RESEARCH` | Host | Evidência específica do cliente para o mecanismo do problema e os limites da teoria | Nenhuma recomendação baseada apenas em um guru |
| `MACRO_SCENARIOS` | Host | Macro lenta relevante e retornos condicionais apenas quando forem materiais | Não inventar previsões nem mudar a estratégia com base em notícias |
| `CANDIDATE_PLANS` | Host | ≥2 caminhos distintos, financiados ou condicionais, com custos de oportunidade | Nenhuma fonte para ação acima do excedente ⇒ CONDICIONAL |
| `DETERMINISTIC_AND_STOCHASTIC_VALIDATION` | Host + calculadora opcional | Conciliação de dinheiro; lacuna da meta em cenário; verificação estrutural de qualidade | Probabilidades não calibradas permanecem ilustrativas |
| `POLICY_CHECK` | Host | Moedas corretas, titularidade da renda, permissões, fontes e viabilidade orçamentária | Falha fechada para incertezas juridicamente relevantes |
| `EXPLAIN_AND_MONITOR` | Host | Conclusões de uma página, ações de 30/90/365 dias e gatilhos de revisão | Sem monitoramento contínuo sem agendador real autorizado |

**Estados preservados: 12/12. Nenhum décimo terceiro estado, nenhuma substituição da máquina de estados original.**

## C. Escopo das funções novas efetivamente implementadas

- **Regras voltadas ao host:** classificação do problema; entrevista de alto valor; fichas de diagnóstico com causa versus hipótese e efeito sobre a meta do usuário; mecanismo alternativo de financiamento e trade-offs; recomendações honestas e status de conclusão; ações mensuráveis de 30/90/365 dias.
- **Verificações determinísticas opcionais:** `scripts/consultation_math.py` usa apenas um cenário de caixa fornecido, na mesma moeda e explicitamente líquido, para a álgebra de retorno fixo com prioridade para a reserva; não é estimador tributário nem previsão de retorno de 5%. `scripts/plan_quality.py` verifica a estrutura JSON especificada e a aritmética e rastreabilidade básicas; **NÃO** produz julgamento real de especialista.
- **Contrato de máquina e demonstração sintética:** `schemas/consultation-v5.3.schema.json`, `examples/v5.3-consultation-shenzhen-SYNTHETIC.json`, `docs/EXAMPLE_PROFESSIONAL_PLAN_v5.3_SHENZHEN.md`.
- **Avaliação comparativa:** `tests/skill_vs_baseline/README.md` e os casos sintéticos de benchmark prescrevem um futuro A/B cego com o mesmo modelo; hoje estão `NOT_RUN`. Os testes que rejeitam um mock genérico **não são prova** de que a v5.3 supera o Codex puro.
- **Memória v5.2 preservada:** adesão opcional e explícita do usuário, todos os portões de autorização de leitura/gravação e nenhum armazenamento no Git. Nenhuma nova operação automática de memória foi acrescentada.

## D. Desvios e segurança da liberação

| Possível afastamento da arquitetura original | Decisão |
|---|---|
| "Novo protocolo de consultoria" poderia sugerir um décimo primeiro domínio | **Não**: fluxo transversal dentro de D01/D03/D04/D09/D10 e dos doze estados originais |
| "Agente de qualidade" poderia ser outro LLM ou runtime | **Não**: pequeno validador de dados, sob demanda e apenas com a biblioteca padrão, executado somente pelo host; não é um novo Agente |
| Sob pressão para recomendar ETFs concretos ou estratégias tributárias sem evidência suficiente | **Explicitamente rejeitado**: a profundidade de D07 fica adiada; os bloqueios de lei atual permanecem em vigor |
| A memória financeira local poderia ser ativada sem consentimento | **Não**: na v5.2 o padrão é DESLIGADO, e a separação de consentimento L1/L2 é mantida |
| Classificar o resultado de um teste como eficácia real de consultoria | **Não**: o A/B cego real com host e a adequação profissional continuam `NOT_TESTED` |
| Liberar sem enviar ao GitHub | **Esclarecido**: apenas um patch local da v5.3; o SHA da `main` do repositório permanece o da v5.2 na verificação, e não há afirmação de publicação remota |

## E. Registros de teste, limites e próximo passo

Comandos e resultados detalhados: `docs/TEST_REPORT_v5.3.md` (registrado após a execução). O SHA da linha de base original está íntegro. Os casos obrigatórios de teste offline de arquitetura/testes, os cinco casos de fumaça e os **novos** testes de contrato de qualidade profissional devem passar. Os testes reais de cliente do Codex/Claude e a validação jurídica local por especialista permanecem **NOT_TESTED** até serem demonstrados; nunca se deduz aprovação a partir da cobertura de código. O `MANIFEST.sha256` existente no GitHub contém um `README.zh-CN.md` removido e o hash antigo do README; atualize-o nos arquivos efetivamente publicados no GitHub antes de uma liberação formal. O patch incremental não sobrescreve de propósito o README do produto que o usuário editou depois.

**Próxima medida bloqueante de sucesso:** no MESMO ambiente de IA, juízes cegos conseguem identificar planos materialmente mais baseados na causa raiz, viáveis e acionáveis, específicos para o cliente, quando se usa a Skill, sem aumento de cálculos tributários inventados nem de violações de privacidade. A v5.3 oferece as regras e o protocolo observável de teste, mas não esse resultado experimental.
