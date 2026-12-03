# Relatório de testes — v5.7.0, sistema de fluxo de caixa em quatro baldes

**Data:** 2026-11-02 · **Branch:** `feat/four-bucket-v5.7` (a partir de `main` @ `9eb67f9`) · **Interpretador:** Python 3.12 (macOS local), matriz de CI 3.10–3.13 (ubuntu-latest)

**Aviso de escopo:** todas as fixtures são **sintéticas**. São testes estruturais e determinísticos offline, **NÃO** execuções ponta a ponta em host real, **NÃO** revisão por planejador licenciado, **NÃO** evidência de resultados financeiros. Cada asserção verifica números reais ou invariantes rígidos; não há asserções baseadas apenas em palavras-chave.

## 1. Nova suíte — `tests/test_four_bucket_v57.py` (41 testes, 41 PASS)

| Classe | Testes | O que é efetivamente verificado |
|---|---|---|
| PersonaDifferentiationTests | 2 | Três perfis (estável / família com dívida / transfronteiriço com reserva ampla) geram percentuais dos baldes diferentes entre si; família ⇒ financeiro = 0, transfronteiriço ⇒ complemento de segurança = 0 enquanto o investimento é > 0; conservação vale em cada caso |
| StableSalaryTests | 2 | Valores exatos: piso 10200,00, segurança 7400,00, social 2000,00, capacidade 2000,00, financeiro 1700,00, não alocado 1700,00; imposto KNOWN_NET; cobertura de estresse 1,96; status quo viável |
| VolatileIncomeTests | 4 | Faixa baixa/típica/alta = 16000/23000/35000; dívida de 18% bloqueia investimento financeiro e social livre; amortização extra de 6650,00; dependentes ⇒ meta heurística de 9 meses (143100,00) versus substituição pelo usuário de 6 = USER_INPUT |
| CrossborderTests | 3 | USD 1500 × 7,23 com câmbio datado convertido exatamente uma vez (alocável 42845,00); reserva ampla ⇒ complemento zero; reserva para meta financiada com ativos existentes, não poupada de novo |
| DeficitTests | 1 | Status DEFICIT, lacuna de 500,00, saque da reserva de 500,00, todos os outros baldes 0, conservação vale com vida **financiada** (8000,00 de 8500,00 do piso) |
| UnknownDataTests | 4 | Histórico de 2 meses ⇒ INSUFFICIENT_HISTORY, sem faixa de cenário, status CONDITIONAL, alegações de taxa de retenção recusadas nos desconhecidos; imposto desconhecido ⇒ UNKNOWN_TAX_CONDITIONAL; caixa de segurança ausente ⇒ lacuna não calculável; renda não recebida excluída (alocável 0,00, DEFICIT) |
| FailClosedTests | 8 | Soma de moedas diferentes sem câmbio datado recusada; valores negativos, NaN e Infinity recusados; mês inválido `2026-13` recusado; `as_of` inválido recusado; `schema_version` errada recusada; campo obrigatório ausente recusado com o nome do campo; fundos simulados da PF nunca contam como caixa de segurança |
| OversubscriptionTests | 2 | Padrão de excesso de renda declarada marcado como INSUSTENTÁVEL; a saída do motor conserva exatamente nas cinco fixtures de plano (Σ baldes + vida financiada + não alocado = alocável, igualdade em Decimal) |
| ReviewTests | 5 | REALLOCATION_NOT_NEW_SAVINGS e flags de não explicado na fixture de gasto excessivo; mês positivo: novas poupanças líquidas de 12500,00, transferências de 3000,00 excluídas, cobertura 2,16; variação frente ao plano de 5800,00; versão de plano errada e realizados ausentes recusados |
| BoundarySemanticsTests | 5 | Capacidade e financeiro acompanhados separadamente; transferência interna excluída do cálculo de poupança (líquido 13000,00 com transferência de 12000); serviço da dívida dentro da vida exatamente uma vez (6400,00, alocável continua 31000,00); defensivo < social equilibrado; a renderização em markdown mostra os quatro baldes e a linha de conservação |
| StdinPrivacyTests | 1 | Resultado com `--input -` idêntico ao resultado com arquivo |
| NoFixedTemplateTests | 2 | Mesma renda, caixa inicial diferente ⇒ segurança 0 e financeiro maior (guiado pela lacuna, não por proporção); inversão de prioridade de dívida de custo alto registrada |
| ExitCodeContractTests | 1 | saída 0 = OK, 2 = DEFICIT, 3 = entrada inválida |

**Notas honestas de correção de regressão:** três erros iniciais nos próprios testes (expectativas de arredondamento de 2 casas e um `assertNotIn` amplo demais) foram corrigidos nos testes, não no motor. O contrato de códigos de saída estava *documentado mas não conectado* no primeiro rascunho da calculadora e foi então implementado no motor (`_die_exit` → 3, DEFICIT → 2), com CI e testes travando o comportamento.

## 2. Smoke das 8 fixtures (CLI, equivalente ao passo do CI)

- As 4 planilhas positivas saem com código 0 (três perfis + um de apenas dois meses, CONDITIONAL); a revisão sai com 0; o déficit sai com **2**; as duas fixtures inválidas saem com **3**, com erros nomeados (a soma de moedas diferentes aponta o câmbio datado ausente; os valores apontam violações de `>= 0`/finito).

## 3. Regressão — suítes existentes

- `tools/check_architecture.py --strict`: **PASS** (10/10 domínios, 12/12 estados, SHA256 da linha de base `552ac0ae…`, todos os portões v5.2→v5.7, incluindo os novos marcadores de quatro baldes).
- `tests/` completo + descoberta unittest interna da Skill e verificação do manifesto: executados no passo de portão de liberação abaixo (ver §4) — **repetir antes do merge; resultados registrados aqui**.
- Não modificados: camadas v5.3–v5.6, sistema de memória, calculadora legada; a asserção de compatibilidade `SKILL_RELEASE='5.1.0'` continua passando sem alteração.

## 4. Portão de liberação (a executar sobre o commit final, antes do PR)

| Etapa | Comando | Resultado |
|---|---|---|
| Arquitetura | `python tools/check_architecture.py --strict` | **PASS** (10/10 domínios, 12/12 estados) |
| Testes do repositório | `python -m unittest discover -s tests -p 'test_*.py' -q` | **341 testes OK** (skipped=4: pulos opcionais preexistentes por falta de `jsonschema`, sem mudança em relação às versões anteriores) |
| Testes da Skill | `python -m unittest discover -s skills/personal-finance-planner/tests -p 'test_*.py' -q` | **46 testes OK** |
| Manifesto | `python tools/manifest.py --write && python tools/manifest.py --verify` | **PASS — 259 arquivos** |
| CI (GitHub) | matriz 3.10–3.13 incluindo o novo passo de smoke da v5.7 | **SUCESSO 4/4** no commit `80373c5` (a primeira execução, em `eeb8b5f`, detectou um digest de MANIFEST desatualizado — o relatório foi editado depois de gerar o manifesto; corrigido reconstruindo o manifesto, uma detecção real do CI) |

**NÃO TESTADO / NÃO EXECUTADO:** execução ponta a ponta autenticada de Codex/Claude Code com dados privados do usuário; teste A/B de aderência a orçamento com e sem Skill; revisão por CFP licenciado; integração viva com banco ou corretora e agendamento automático (ambos proibidos por desenho). Passar nestes testes não é prova de adequação financeira nem de melhoria de comportamento.
