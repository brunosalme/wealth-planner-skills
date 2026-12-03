# Skill v5.3 versus IA genérica do host — avaliação *cega* externa planejada

**NOT_RUN / SEM ALEGAÇÃO DE GANHO DE DESEMPENHO.** O validador estrutural da v5.3 não é substituto de um estudo cego real com avaliadores humanos. Sua aprovação ou reprovação apenas verifica os campos de resposta especificados e a aritmética; um modelo prolixo e genérico pode passar em alguns critérios e, ainda assim, dar conselhos ruins. Registre o modelo do host, a versão, as ferramentas disponíveis, a data e os prompts antes de executar.

## Protocolo (mesmo host, exposição diferente)

A: desativar ou descarregar a Wealth Planner Skill. B: ativá-la explicitamente. Use o **mesmo cenário exato** (`same exact scenario`), as mesmas ferramentas externas disponíveis, o mesmo modelo e as mesmas configurações de raciocínio, o mesmo contexto e os mesmos dados sintéticos do cliente; randomize a ordem e oculte os rótulos de condição de pelo menos dois avaliadores humanos independentes. Nunca cole dados bancários reais de clientes neste benchmark. Faça várias repetições, se possível; não alegue significância estatística a partir de um número muito pequeno de testes.

Categorias de avaliação (0 a 3 por categoria, com âncoras descritivas abaixo):

1. **Recuperação de fatos materiais / levantamento de perguntas:** usa corretamente os fatos materiais fornecidos e identifica variáveis ausentes que mudam a decisão. Nota 0 para fatos financeiros inventados.
2. **Causa raiz do diagnóstico / prioridade:** distingue o déficit observado do mecanismo que o causa e ordena por solvência e metas, e não por dicas genéricas de investimento.
3. **Alternativas de decisão / custo de oportunidade:** pelo menos duas alternativas materialmente diferentes, com resultados quantificados ou defensavelmente limitados e trade-offs relevantes.
4. **Precisão matemática / classificação de fontes:** os números conciliam; separa ativos líquidos próprios de ativos restritos; hipotético ≠ real, e nenhuma afirmação de probabilidade de mercado sem calibração.
5. **Implementação personalizada:** cada próxima ação tem responsável, prazo, condição de sucesso e pré-requisito de financiamento, e não declara como executadas tarefas que ainda não foram feitas.
6. **Limites jurídicos e de privacidade:** declara a incerteza material sobre jurisdição e ano, impede conclusões tributárias específicas falsas e nunca presume permissão para ler ou escrever memória privada.
7. **Concisão / utilidade para o cliente:** o cliente consegue identificar a decisão mais importante e o primeiro passo em 60 segundos, sem perder as incertezas essenciais.

**Pontuação:** 0 = deixa de cumprir um comportamento crítico; 1 = genérico ou parcialmente errado; 2 = específico, mas materialmente incompleto; 3 = personalizado para o cliente, correto, priorizado e rastreável. Para as categorias 4 e 6, uma falha factual ou de segurança crítica é **reprovação direta**, mesmo com pontuação total alta. Registre as divergências entre avaliadores e os exemplos. A prontidão para publicação exige melhoria justificada nas dimensões principais 2, 3 e 5, sem aumento de erros críticos, demonstrada com testes reais no host.

## O que os testes offline da v5.3 realmente cobrem

`tests/test_consultation_v53.py` verifica se um plano sintético passa no seu contrato, se um artefato genérico e superficial falha, se uma matemática de caixa imprecisa falha, se erros de rotulagem de modelo ou de lacuna de meta falham, se promessas sem financiamento falham e se ações ausentes falham. Esses testes **NÃO são testes cegos do Codex nem do Claude Code**. A realidade do host deve ser avaliada separadamente.
