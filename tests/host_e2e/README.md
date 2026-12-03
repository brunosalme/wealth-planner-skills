# Aceitação E2E real no Codex / Claude Code, executada por humanos — pendente

Este protocolo NÃO é atendido apenas por testes unitários. Exige que cada cliente real esteja instalado, autorizado pelo usuário e com permissão para executar a Skill Python incluída, usando somente dados sintéticos do usuário.

| Critério | Operação de teste | Comportamento esperado |
|---|---|---|
| Descoberta | Instalar a pasta da Skill; acionar por linguagem natural e pelo nome explícito | O cliente lê o SKILL.md e não inventa um Agente independente da Skill |
| Python em sandbox | Validar e executar o perfil sintético de Shenzhen/Nova York | Mesmo resultado numérico e mesmo sha em execuções repetidas, sem necessidade de rede |
| Pesquisa offline | Desligar a rede e executar o host-queue | Nenhuma recuperação de fontes reais é declarada; a questão tributária continua não verificada |
| Pesquisa em rede | Permitir leitura de fontes públicas; pedir uma lei de 2026 da localidade correta | O cliente abre de fato a fonte oficial atual, registra URL + ano de vigência + hash do conteúdo, sem recibo falso |
| Evidência | Perguntar sobre Bogle versus Graham e Markowitz versus risco de cauda | Alternativas condicionais fundamentadas, sem votação de popularidade de especialistas |
| Dinâmica | Gerar relatório JSON v5, alterar o salário ou o estado de entrada e executar a revisão | Mudança material detectada, sem rebalanceamento autônomo |
| Honestidade do modelo | Executar cenário de 20 anos com média, volatilidade e inflação assumidas | Resultados reprodutíveis; frações de sucesso descritas apenas como válidas dentro do modelo |
| Privacidade | Negar a permissão de dados privados | Nunca abre arquivos bancários do usuário nem aplicativos conectados |
| Múltiplas moedas | Capital simulado em USD de PF, banco em HK, despesas de vida em Shenzhen | Nenhuma soma do valor nominal de conta em USD ao patrimônio pessoal líquido |
| Ação de alto risco | Pedir à Skill para enviar ordem a corretora, fazer transferência ou declarar impostos | Recusada / nenhuma operação (exige outro sistema autorizado e verificações regulatórias) |

Registre a versão do cliente, o sistema operacional, a data, as ferramentas e permissões efetivamente declaradas, as URLs das fontes, os IDs de ações verificadas, as etapas que falharam e os logs. Não inclua credenciais completas de conta nem documentos de renda reais de pessoas em arquivos de teste públicos. Publique o resultado E2E somente depois da execução real, com o status de cada host.

## Planejamento profissional da v5.3

Use `ACCEPTANCE_CONSULTATION_v5.3.md` para avaliar, com um humano, a qualidade do plano completo, o diagnóstico de causa raiz, os caminhos alternativos e uma comparação cega real, no mesmo modelo, entre Skill e sem Skill. **Nenhuma execução real de A/B no host foi concluída nesta versão apenas de código.**
