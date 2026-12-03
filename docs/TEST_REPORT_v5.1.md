# Testes da v5.1.0, comparação com a arquitetura e pendências de aceitação

- **Data de execução**: 2026-10-11.
- **Máquina**: Python 3.13; apenas offline e sistema de arquivos local.
- **Base de construção**: código-fonte da v5.0.0; a base de aceitação arquitetural é o arquivo original de planejamento v0.4, não a estrutura de código da própria v5.
- **SHA256 da base**: `552ac0ae1a7150fba23ae5a55a5fa6347b59d303a01b3517ed098a56a8a358bb`.

| Verificação | Resultado real | O que comprova / o que não comprova |
|---|---|---|
| Guarda estática da arquitetura `tools/check_architecture.py --strict` | **PASS** | O texto original v0.4 não foi alterado, há 10 módulos, 12 etapas, recursos obrigatórios, links válidos da Skill e o relatório de comparação existem; não comprova que a orientação profissional esteja correta |
| Testes unitários da Skill antiga | **46 PASS** | Regressão da matemática e do parser antigos; não é execução de ferramentas pelo host |
| Testes da raiz do repositório (incluindo os novos casos Skill-First e de arquitetura) | **108 PASS** | Matemática reproduzível, 5 casos sintéticos, proteção por hash do texto original, restrições de papéis, permissões e documentos de pesquisa; não é verificação de normas financeiras |
| Total | **154 PASS** | Cobre apenas os testes automáticos locais |
| Verificação de compilação Python | **PASS** | Compila; não garante ausência de erros desconhecidos em tempo de execução |
| Verificação de sintaxe JSON | **55/55 PASS** | Os JSON são analisáveis; não significa que todas as implicações regulatórias ou os schemas foram validados |
| CLI dos 5 casos fictícios | **5/5 PASS** | Shenzhen, Xangai, Nova York, Chicago e PF transfronteiriça rodam offline; não se afirma que os valores oficiais de imposto foram verificados |
| Versão do pacote da Skill / versão do módulo de cálculo antigo | **5.1.0 / 5.0.0** | Origem de cada versão corretamente distinguida; esquema de entrada antigo mantido compatível |
| Carregamento real da Skill no Codex / uso de ferramentas web | **NOT_TESTED** | Precisa de uma sessão real do host do usuário para validar |
| Carregamento real da Skill no Claude Code / uso de ferramentas web | **NOT_TESTED** | Idem |
| Busca real e interpretação de fontes tributárias oficiais | **NOT_TESTED** | Não há hoje um motor completo de regras tributárias confirmado por especialista autorizado |
| Conexão real com corretoras/bancos, execução de investimentos e agendamento em segundo plano | **NOT_IMPLEMENTED** | A Skill proíbe execução automática de movimentações financeiras e não envia dados em segredo |

## Regressões que os novos testes evitam especificamente

- Alterar o hash da linha de base original sem confirmação do autor gera erro.
- Remover qualquer um dos dez domínios ou das doze etapas provoca diferença estrutural.
- `host-queue` não pode ser descrito como etapa obrigatória nem como chamada remota real.
- Valores de imposto não verificados e execuções de pesquisa macro ou calibração de Monte Carlo devem permanecer marcados como desconhecidos.
- Saldos simulados de PF não podem ser tratados como patrimônio líquido do titular; real e dólar não podem ser misturados sem câmbio com data.
- A jurisdição de Nova York e a de Illinois têm escopos diferentes; as regras tributárias de Nova York não podem ser aplicadas a Chicago.
- A revisão dinâmica não é monitoramento permanente: só é executada com base em um snapshot legítimo já existente ou em um evento.

## Situação da entrega

**Pode ser publicada como Developer Preview / versão reestruturada de documentação e ferramentas Skill-First.** A aceitação local da estrutura e dos cálculos de exemplo foi aprovada, mas as **duas ponta a ponta reais nos hosts principais não foram concluídas**; não é possível declarar que todas as capacidades profissionais da v0.4 original estejam em estado de produção.

Para a comparação item a item, veja `docs/ARCHITECTURE_ALIGNMENT_v5.1.0.md`; cada desenvolvimento concluído deve passar pelo mesmo fluxo com `docs/DEVELOPMENT_RELEASE_GATE.md`.
