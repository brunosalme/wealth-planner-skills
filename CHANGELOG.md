# Changelog

## v5.7.0 — Sistema de gestão de fluxo de caixa em quatro baldes (2026-11-02)

- **Camada de orçamento mensal, não um novo Agente:** divide a renda *recebida* de um período em quatro baldes — A segurança e poupança, B vida (piso necessário), C investimento necessário (capacidade + financeiro + capital do negócio), D social e discricionário — com conservação exata em `Decimal` (`alocável = Σ baldes + não alocado`, verificada em cada execução).
- **Nenhuma proporção fixa em lugar nenhum.** A alocação segue uma cascata de prioridades em seis etapas (renda recebida → piso de vida → lacuna de reserva → verificação de dívida de custo alto → elegibilidade para investimento → alocar/comparar); as únicas constantes (limite de 8% a.a., fração de 0,5 para preenchimento de lacuna, reservas de 3/6/9 meses) aparecem em todas as saídas como premissas HEURÍSTICAS_EDITÁVEIS que o usuário pode substituir.
- **Modelo de três camadas contra dupla contagem:** L1 livro de fatos → L2 orçamento de quatro baldes → L3 pool de finalidade do Master Plan (referenciado via `master_plan_links`, nunca somado de novo). O caixa elegível para segurança fica estritamente separado dos fundos simulados da PF, investimentos restritos, NAV da corretora e valores não recebidos.
- **Tratamento honesto das incógnitas:** renda variável usa ao menos 6 meses recorrentes para uma faixa baixa/típica/alta; menos meses resultam em INSUFFICIENT_HISTORY, com recusa explícita em afirmar "renda normal" ou taxas de retenção. Imposto desconhecido mantém todo valor investível como condicional. Piso maior que a renda gera uma lacuna DEFICIT (nunca "poupança negativa"); `no_change_recommended` pode ser honestamente verdadeiro.
- **Revisão de fim de mês (`review`):** variação planejado-versus-realizado por balde, **novas poupanças líquidas** (renda − consumo) com transferências internas e ganhos de mercado excluídos, e a flag `REALLOCATION_NOT_NEW_SAVINGS` quando os valores investidos superam o caixa retido.
- **Engenharia de falha fechada:** apenas biblioteca padrão e `Decimal`, offline; entrada por stdin (`--input -`) preferida para que dados privados não fiquem em disco; somas entre moedas sem câmbio datado são recusadas (saída 3); valores NaN/Infinity/negativos e datas malformadas são recusados com erros nomeados. Contrato de códigos de saída: 0 OK/CONDITIONAL, 2 DEFICIT, 3 inválido.
- Adicionados `four_bucket_math.py`, schemas JSON de entrada e saída, referência do método de decisão orçamentária, guia de fluxo de trabalho, modelo de preenchimento, 8 fixtures sintéticas (três perfis diferenciados, déficit, histórico insuficiente, duas inválidas, acompanhamento de revisão) e 41 testes. Os exemplos públicos são **sintéticos por desenho**; dados reais de finanças pessoais nunca entram no repositório.
- Mantida a arquitetura original v0.4 (dez domínios, doze estados), a fronteira Skill-First, todas as camadas v5.3–v5.6, a memória desligada por padrão e o invariante de nenhuma ação automatizada. Relatório de alinhamento: `docs/ARCHITECTURE_ALIGNMENT_v5.7.0.md`.

## v5.6.1 — Correção de integridade do Master Plan + kit controlado de avaliação da experiência do usuário (2026-10-12)

- Correção de uma lacuna demonstrada no validador: valores `RECONCILED` ou de enum inválidos arbitrários podiam passar mesmo com saldos desconhecidos. Passa a aplicar o JSON Schema distribuído sem dependência externa e a cruzar ativos e passivos próprios desconhecidos com as alegações de conciliação.
- Planos marcados como `USER_APPROVED` agora exigem uma referência de aprovação não vazia, obtida em separado; a referência é uma nota de auditoria, **não** autenticação do usuário. O JSON de Master Plan já existente em status DRAFT e CONDITIONAL continua compatível (`schema_version=5.6.0`).
- Acréscimo de casos sintéticos de regressão para enums e tipos aninhados inválidos, campos extras, campos obrigatórios ausentes, datas impossíveis, dívidas não resolvidas, mudanças de schema não suportadas e flags falsas de conclusão e aprovação; CI do GitHub estendido.
- Acréscimo de um **kit de pontuação** reprodutível, cego e revisado por humanos, para avaliação Skill versus IA comum no mesmo host, e uma lista de aceitação em host real. Só foi executado um **dry-run sintético do harness**; as execuções reais de Codex/Claude Code e o A/B independente continuam **NOT_RUN**. Nenhuma afirmação de melhoria comprovada de desempenho do modelo.
- Mantidas a arquitetura original v0.4 (dez domínios e doze estados), Skill-First, portões de segurança, memória privada opcional e os métodos profissionais de planejamento existentes. Nem algoritmos nem serviços financeiros foram materialmente ampliados.

## v5.6.0 — Master Plan Financeiro Pessoal e Governança (2026-10-12)

- **Entregável principal, não um novo Agente:** uma carta de patrimônio pessoal controlada pelo usuário: um único livro de ativos e passivos, obrigações de metas de vida com datas, finalidades de destinação sem dupla contagem, regras de decisão condicionais, opções pareadas com estresse, ações de 30/90/365 dias com responsáveis, painel de revisão e aprovações.
- Os métodos sintetizam o processo **público** do CFP e os conceitos organizacionais públicos de finalidade por liquidez/estilo de vida/crescimento/legado versus liquidez/longevidade/legado; sem afiliação, sem cópia de modelos proprietários e sem implicar retornos superiores comprovados.
- Acrescentado o `master_plan_quality.py` opcional, com verificações estáticas, de titularidade, de moeda, de sobreposição de finalidades, de imposto desconhecido e de evidência de ações; JSON Schema correspondente, modelo de Markdown para o cliente, dois casos positivos sintéticos e um caso negativo deliberado, com testes.
- Mantidos **Skill-First** e os dez domínios e doze estados da arquitetura original v0.4, com validadores opcionais apenas; sem Agente independente, seletor de fundos, transferências, declaração de impostos, nova conexão externa nem monitor em segundo plano.
- Exige novo alinhamento com a arquitetura original e relata o que foi de fato testado e o que não foi, sem alegar falsa certificação profissional.


## v5.5.0 — Estruturação para traders transfronteiriços e qualidade de planos reais (2026-10-12)

- Ramo profissional opcional **Skill-First** para clientes com pagamentos relevantes de PF em dinheiro, lucro e patrimônio próprios em corretora, pagamentos de banco no exterior e dívida alavancada de veículo. Sem escrita em contas externas, sem Agente independente, sem transferência oculta, sem daemon em segundo plano e sem seletor de produtos de investimento.
- Nova guarda de contabilidade e de evidências: créditos bancários (informados pelo usuário versus documentados), NAV da corretora pessoal (de propriedade) versus lucro/prejuízo realizado e não realizado, transferências internas entre banco e corretora, fundos simulados da PF que não são do titular, e serviço de caixa do empréstimo do veículo versus redução de principal. Despesas discricionárias anteriores aparecem como cenário de reconfirmação, sem serem descartadas silenciosamente nem duplicadas.
- Política explícita de **continuar o planejamento não tributário útil mesmo com impostos desconhecidos**: cascata de caixa, duas ou mais opções condicionais, cenário conjunto de perda de pagamentos e queda da corretora, ações mensuráveis de 30/90/365 dias. Nenhum percentual tributário arbitrário é tratado como lei; nenhuma reserva é presumida a partir de um mês de boa renda.
- Acrescentados `trader_wealth_reconcile.py` e `trader_plan_quality.py` opcionais, apenas com biblioteca padrão, além de fixture sintética (não de cliente real) e testes negativos. Os auxiliares validam apenas aritmética e estrutura do relatório e não são consultores financeiros ou tributários autônomos.
- A Skill deve declarar a **versão realmente carregada e instalada**, já que uma cópia antiga v5.1.0 no host pode coexistir com uma fonte mais nova no GitHub. `/tmp` não garante remoção ao reiniciar; evitar gravar dados financeiros sensíveis em projetos públicos ou em arquivos temporários sem proteção.
- O SHA256 da arquitetura original v0.4 não mudou; contrato de alinhamento obrigatório dos dez domínios e doze estados atualizado, e comparação de release. **O teste ponta a ponta no host real e a vantagem cega Skill versus sem Skill permanecem NOT_TESTED.**

## v5.4.0 — Atribuição de comportamento a valor no planejamento financeiro (2026-10-12)

- Exige a cadeia comportamento → mecanismo financeiro → contrafactual pareado → métrica observada de revisão para planos financeiros completos relevantes, separando novas poupanças, realocação e retorno hipotético. Acrescentados utilitários opcionais de aritmética e de qualidade da v5.4 e testes sintéticos. Não se afirma valor causal real nem validação em host real.

## v5.3.0 — Protocolo de consultoria profissional para planejamento financeiro (2026-10-12)

- Reforçado o planejamento para clientes profissionais de forma **Skill-First**: entrevista orientada à decisão, cartões de diagnóstico de problemas, causa raiz versus hipótese, prioridades relevantes, pelo menos duas opções viáveis ou condicionais materialmente distintas, lacuna quantitativa de poupança e metas, registro de ações de 30/90/365 dias sob responsabilidade do usuário e revisão verdadeira.
- Integrado o fluxo de trabalho em `SKILL.md` e nos protocolos de relatório e de estados **sem** acrescentar um décimo primeiro domínio, um décimo terceiro estado de fluxo de trabalho, um Agente independente nem um novo backend de rede obrigatório. Recomendações avançadas de ETFs ou produtos solicitadas pelo usuário continuam adiadas.
- Acrescentados o `consultation_math.py` opcional, com cálculo de reserva primeiro, o `plan_quality.py`, um schema JSON de relatório, um exemplo sintético de cliente de Shenzhen e testes de regressão que separam explicitamente a qualidade estrutural da expertise real.
- Acrescentado um protocolo de avaliação **cega Skill versus host sem Skill** (NOT_RUN) e a documentação de aceitação ponta a ponta do Codex/Claude Code real (NOT_TESTED).
- Acrescentado utilitário de geração e verificação de manifesto para o checkout real do GitHub; intencionalmente não sobrescreve um README de produto editado separadamente no GitHub.
- A arquitetura original v0.4 continua imutável; relatório `docs/ARCHITECTURE_ALIGNMENT_v5.3.0.md`; nenhuma alegação de consultoria financeira licenciada ou de melhoria de desempenho antes de testes independentes.


## v5.2.0 — Memória local persistente opcional, sem novo Agente (2026-10-11)

- Acrescentado estado criptografado local, opt-in e **desligado por padrão**: perfil mínimo datado, fatos financeiros, decisões de planejamento curtas, snapshots de revisão e diferenças sob demanda. Independente do runtime do Agente hospedeiro.
- Caminhos separados para a chave privada e o cofre criptografado; AES-256-GCM, sem fallback para texto claro, permissões POSIX restritivas nos arquivos, nenhuma gravação no repositório, atualizações atômicas, trava entre processos e revisões com compare-and-swap.
- Instruções ao host com consentimento primeiro (L1 leitura, L2 cada gravação ou exclusão); pré-visualização com digest de alterações para evitar divergência acidental do conteúdo; limpeza criptografada total, esquecimento de campos e por categoria, e exportação em texto claro opcional com avisos. Não é prova criptográfica de aprovação humana.
- Acrescentados testes negativos de segurança e de privacidade, demonstração de CLI com duas sessões no mesmo diretório, referências portáteis da Skill e a guarda de comparação com a arquitetura original v0.4.
- Mantidos dez domínios, doze estados, as salvaguardas financeiras e as calculadoras opcionais; o teste ponta a ponta real do Codex/Claude Code é **NOT_TESTED**. Sem daemon em segundo plano nem sincronização de conta.


## v5.1.0 — Refatoração Skill-first, portão de arquitetura original (2026-10-11)

- Realinhado com a *arquitetura geral original v0.4 e o plano de lacunas*, sem excluir nenhum dos dez domínios profissionais originais nem dos doze estados de fluxo de trabalho.
- Novo `SKILL.md` conciso: **o agente hospedeiro executa as ferramentas diretamente**; `host-queue` legado é apenas opcional, não um mecanismo de execução obrigatório do host.
- Acrescentados fluxos de trabalho focados e protocolos de referência separados para pesquisa de fontes pelo host, conflitos entre evidência e política, regras por jurisdição, portões de risco e liquidez, revisões dinâmicas **sob demanda** e contrato de relatório e de auditoria.
- Mantido o backend determinístico da v5.0.0 para matemática opcional reproduzível; versão da Skill 5.1.0 informada separadamente da versão da matemática 5.0.0, para não alegar falsamente previsões melhoradas.
- Acrescentada a guarda estrutural da arquitetura original e a **exigência de comparação por release**; CI estendido para executar a guarda de release junto com os testes unitários.
- Sem nenhum produto financeiro ou tributário licenciado novo, nem serviços autônomos de banco ou negociação; sem alegação de previsão calibrada nem verificação em host real.

---

# Change Log

## 5.0.0 (2026-10-11) — prévia para desenvolvedores

Alterações reais de código-fonte, testadas, e não uma alegação de certificação de release:

- A fila de ações do host está incluída na saída integrada e continua declarativa; a validação de manifesto/recibo da v0.4 foi reaproveitada (sem falsa execução de ferramentas).
- O grafo de teorias interdisciplinares da v0.3 agora é selecionado e comparado no fluxo normal de `run`.
- Verificação prévia de data de vigência, domínio oficial e escopo para pacotes legais fornecidos externamente; identificação de questões de ciclo de vida e de residência fiscal entre os pontos de contato legais, sem fingir certificação jurídica.
- Triagem de questões de ciclo de vida, poupança, passivos, seguros e herança.
- Diagnósticos de pesos, taxas, covariância e distância de alvo da carteira, com verificações PSD.
- Matemática de anuidade pura para metas; reservas de emergência separadas dos ativos investíveis.
- Modelo de cenários Monte Carlo de 10 a 50 anos com semente, incluindo renda, despesas, aposentadoria opcional, interrupção de renda e inflação, e limitações explícitas.
- Triagem heurística de retirada inicial para independência financeira. Retornos e premissas de fonte continuam fornecidos pelo usuário, sem calibração.
- Comparação manual de relatórios anteriores e atuais com mudanças materiais e gatilhos de ano fiscal e jurisdição; o usuário autoriza o armazenamento em separado. Hashes versionados de entrada, modelo e evidência.
- Separação de múltiplas moedas e auxiliar explícito de conversão cambial; nunca se infere tributação ou permissões transfronteiriças a partir do local da conta.
- Novo `wealth_v5.py` autônomo, cinco perfis sintéticos de teste, documentos, testes e CI. Os 73 testes antigos da v0.4/v0.3 continuam válidos.

### Explicitamente **não** implementado nem certificado

- Nenhum motor tributário local completo e vinculado ao ano corrente, nenhuma calculadora de tratados, nenhuma calculadora de elegibilidade para Seguridade Social ou 401(k).
- Nenhuma calibração precisa com dados macro em tempo real, nenhuma previsão estocástica de regimes com caudas pesadas, nenhuma probabilidade de independência financeira verificada de forma independente.
- Nenhum agente independente do host, nenhuma sincronização automática entre contas, nenhum agendador em segundo plano, nenhuma negociação em corretora nem declaração automática de impostos.
- Nenhuma execução real, de ponta a ponta, da instalação e da pesquisa no host Claude/Codex do usuário, nem publicação no GitHub.

## 0.4.0

Perfil Python portátil legado + declarações de capacidade + protocolo de tarefas com recibos de fonte e cinco casos hipotéticos entre jurisdições. Veja `docs/ARCHITECTURE_v0.4.md`.

## 5.1.0 (2026-10-11) — alinhamento Skill-first, auditoria da arquitetura original

- Fixada a **arquitetura original exata v0.4** em `docs/BASELINE_ORIGINAL_v0.4.md`, com SHA256 registrado; não substituiu nem diluiu os dez domínios ou os doze estados.
- Reescrito o `SKILL.md` para delegar descoberta, recuperação, raciocínio e uso de ferramentas diretamente aos **agentes hospedeiros** autorizados; `host-queue` fica explicitamente opcional, não um runtime autônomo nem um primeiro passo obrigatório.
- Acrescentados protocolos separados e focados para pesquisa de fontes pelo host, conflitos entre evidência e política, regras por jurisdição, portões de risco e liquidez, revisões dinâmicas **sob demanda** e contrato de relatório e de auditoria.
- Mantido o backend determinístico da v5.0.0 para matemática reproduzível opcional; a Skill v5.1.0 foi informada separadamente da versão da matemática v5.0.0, para não alegar previsão atualizada.
- Acrescentada a guarda estrutural da arquitetura original e a **exigência de comparação por release**; CI estendido para executar a guarda de release junto com os testes unitários.
- Publicados o amadurecimento honesto, as lacunas remanescentes e a especificação manual de aceitação ponta a ponta no host real. **Nenhuma alegação de testes ao vivo bem-sucedidos no Codex/Claude Code.**
