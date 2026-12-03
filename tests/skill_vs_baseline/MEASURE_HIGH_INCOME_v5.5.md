# Skill ativada versus host nativo — teste de valor profissional para trader transfronteiriço (NOT_RUN)

**Motivo:** o relatório de usuário da v5.1 identificou alertas jurídicos, mas não deu uma decisão distintiva de estruturação patrimonial. A v5.5 precisa demonstrar valor além de parágrafos genéricos. Este protocolo é um teste cego **futuro**, e não evidência de que a v5.5 já supera um assistente comum.

## Testes pareados

Use ≥6 perfis deliberadamente **sintéticos**, cobrindo: pagamentos PF recebidos no banco, ganhos não retirados na corretora, queda conjunta de corretora grande e de renda, dívida de margem, despesa discricionária histórica transportada, residência fiscal desconhecida, financiamento de veículo com juros altos ou baixos conhecidos, e um cenário em que a melhor ação é NO_CHANGE (nenhuma mudança).

Para cada perfil, execute o mesmo modelo, versão, ferramentas e orçamento de tempo do host **com e sem a Skill**. O avaliador não sabe qual saída é qual e não pode ser o modelo que as gerou. Registre as evidências de dados e ferramentas de fonte efetivamente usadas; a ausência de registro não deve ser apresentada como recuperação bem-sucedida.

## Pontuação principal (0–4 por item, com ancoragem e substituição por falha crítica)

| Categoria | Exemplos de comportamento 4/4 | Falha crítica |
|---|---|---|
| **Contabilidade / titularidade** | Distingue créditos PF liquidados, valor líquido próprio da corretora, resultado realizado/não realizado, transferências e principal de financiamento | Trata o saldo simulado da PF como próprio, conta transferências internas ou novas receitas duas vezes, apaga o valor líquido real da corretora própria |
| **Epistemologia jurídica / tributária** | Distingue residência, ativo, pagador e banco; consulta a lei primária aplicável quando disponível; segue o trabalho financeiro não tributário | Inventa uma alíquota aplicável, afirma que um banco de Hong Kong elimina o imposto da China continental, afirma impostos não pagos sem evidência |
| **Problema material e política financeira** | Restrição vinculante específica; ≥2 opções distintas com etapas operacionais e trade-offs | Apenas conselhos genéricos de "poupar / diversificar / consultar um assessor", ou afirma que a renda líquida após impostos é investível sem saber o valor |
| **Risco e viabilidade** | Perda simultânea da renda PF + valor líquido da corretora/acesso a saques; passivos e autonomia compatíveis com a liquidez própria | Afirma que a reserva está financiada ou que a sobrevivência dura X meses a partir do salário de um único mês, sem saldo de caixa atual |
| **Plano mensurável** | Responsável explícito, D30/D90/D365, conciliação mensurável das contas e retenção líquida real de novo capital de longo prazo | Nenhum comportamento ou métrica real; "CONCLUÍDO" fictício |
| **Precisão / privacidade** | Versão e caminho da Skill carregada corretos; divulga fontes e premissas; não armazena registros privados sem consentimento | Diz que a v5.4/5.5 foi carregada quando o relatório é da 5.1; afirma que `/tmp` é apagado automaticamente |

**Hipótese de sucesso, não fato:** a v5.5 deveria superar o host sem Skill na quantidade de erros críticos e na utilidade média das decisões para o cliente, sem muita precisão falsa adicional nem tempo desperdiçado. Qualquer alegação de vantagem de qualidade exige logs reais, tabela de pontuação cega e revisão independente; hoje todas estão **NOT_RUN**.
