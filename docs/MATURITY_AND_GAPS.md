# Wealth Planner Skill v5.3 — Developer Preview, Skill-First

**Linha de base vinculante:** plano original v0.4 (10 domínios profissionais; 12 estados), SHA256 inalterado. O host Codex/Claude Code faz a busca, a pesquisa, a inferência, o trabalho com arquivos e os cálculos; a Skill fornece os métodos profissionais e os portões de qualidade voltados ao usuário. A calculadora opcional e a memória local criptografada são apenas utilitários de apoio.

## Implementado e testado offline

- Procedimento de consultoria para plano completo da v5.3: **entrevista → diagnóstico específico do cliente → causa raiz versus hipótese → comparação de opções → execução priorizada → revisão**.
- Auxiliar matemático que exclui a reserva de emergência e o caixa de curto prazo e recompõe a lacuna antes de modelar as contribuições; aviso de que os retornos fixos hipotéticos não são previsões.
- Verificador estrutural de aceitação de relatórios, que detecta causa raiz ausente, ações sem vínculo, inconsistências aritméticas, premissas acima do orçamento e alegações de ação não autorizada.
- Plano de exemplo sintético de Shenzhen e protocolo planejado de avaliação cega A/B. As funções antigas de tributação/jurídico/teoria/cenário/memória foram mantidas com o escopo anterior.

## Ainda faltando ou não comprovado

1. **Eficácia real no cliente do host**: a execução da consultoria no Codex e no Claude Code e o A/B cego sem Skill estão **NOT_TESTED**; o teste de contraste com mock não estabelece ganho de qualidade percebido pelo usuário.
2. **Competência financeira**: revisão independente por planejador, seguros completos, herança, previdência social, obrigações familiares e verificação real de extratos não concluídas.
3. **Jurisdição local**: não há motor tributário certificado por país/estado; a validade das fontes depende da busca real do host; a consultoria jurídica transfronteiriça exige verificação profissional.
4. **Carteira**: não há alocação avançada de ativos após impostos e custos, adequação de produtos por região nem otimização de taxas/carteira; adiado de propósito para a v5.3.
5. **Economia**: as premissas de retorno e inflação dos exemplos são sintéticas; as simulações estocásticas não são previsões calibradas.
6. **Memória**: a memória local criptografada opcional tem apenas testes parciais no sistema operacional; não há sincronização por padrão, monitoramento sem supervisão nem E2E real entre hosts.
7. **Publicação**: a implementação da v5.3 foi criada como patch/snapshot local em relação à `main` do GitHub inspecionada, e não foi enviada por este ambiente; o README do produto no GitHub é mantido separadamente e não deve ser sobrescrito por uma cópia antiga em ZIP.

**Documentação de liberação:** `ARCHITECTURE_ALIGNMENT_v5.3.0.md`, `TEST_REPORT_v5.3.md`, `DEVELOPMENT_RELEASE_GATE.md`. Não afirme que a qualidade do planejamento profissional está comprovada só porque as verificações unitárias ou estruturais passaram.

## Entregável adicional da v5.6 — Plano Mestre de Patrimônio Pessoal (Developer Preview)

- Acrescentada uma carta patrimonial abrangente, de nível profissional e **de posse do cliente** (livro único de ativos próprios, metas de ciclo de vida, destinações de finalidade usadas uma única vez, regras de política condicional, status quo/alternativa/estresse, ações de 30/90/365 dias e placar de revisão), que o host pode produzir usando o modelo opcional.
- Não cria um novo Agente consultor financeiro, motor de negociação, conta de gestão de patrimônio, serviço fiduciário nem monitor automático. O `master_plan_quality.py` opcional é apenas um auxiliar estático/de auditoria.
- Não está completo: cálculos tributários atuais, verificação de registros do cliente e de titularidade efetiva, calibração de risco de renda/carteira, implementação plenamente operacional de aposentadoria/sucessão, E2E consentido em host real, comparação cega da qualidade das recomendações.
- Considere sempre `docs/ARCHITECTURE_ALIGNMENT_v5.6.0.md` e `docs/TEST_REPORT_v5.6.md` como evidência atual específica da liberação; as seções anteriores são mantidas apenas como contexto histórico.

## Entregável adicional da v5.7 — Gestão de fluxo de caixa em quatro contas (Developer Preview)

- Implementado e testado offline: motor de alocação mensal em quatro contas (conservação exata em `Decimal`, cascata de prioridades, premissas editáveis, semântica de lacuna DEFICIT, falha fechada para câmbio/validação, contrato de códigos de saída 0/2/3), revisão de fim de mês com separação entre poupança nova e realocação, referência do método de decisão orçamentária de seis etapas, modelo para preenchimento, 8 exemplos sintéticos e 41 testes em três perfis diferenciados.
- Ainda não comprovado: aderência real ao orçamento por usuários reais (sem execução de A/B), ótimos calibrados de meses de reserva (3/6/9 são convenções de ordenação), ingestão de extratos de contas (os fatos são informados pelo usuário por desenho), E2E no host com dados privados (NOT_RUN por política), revisão por planejador licenciado. A *rejeição* de proporções fixas é testada estruturalmente; não é uma afirmação de que esta alocação supera qualquer regra específica para qualquer família específica.
- Considere `docs/ARCHITECTURE_ALIGNMENT_v5.7.0.md` e `docs/TEST_REPORT_v5.7.md` como evidência atual específica da liberação; as seções anteriores são mantidas como contexto histórico.
