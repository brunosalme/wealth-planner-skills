# Wealth Planner v5.6: o valor central do Personal Wealth Master Plan

**A nova versão não responde "em qual fundo devo investir?", mas sim: "em cinco ou vinte anos, que responsabilidade cada real que é realmente meu vai assumir, com base em quais condições eu tomo decisões e como verifico se a decisão deu certo?"**

## Entregáveis (quando o usuário solicita um planejamento financeiro completo)

1. `Whole Wealth Statement`: caixa, **patrimônio líquido** de títulos, ativos restritos e empréstimos, com titularidade e datas explícitas; cada item é contado apenas uma vez.
2. `Goal & Liability Register`: prazos e moedas de metas de vida, educação, compra de imóvel, aposentadoria de longo prazo, negócio, saúde e herança opcional; não se inventam metas de vida pelo usuário.
3. `Wealth Purpose Map`: Liquidez / Estilo de vida / Longevidade / Crescimento / Legado, com restrições de proteção como impostos e negócio; a marcação de finalidade não equivale a uma transferência real nem a um novo ativo.
4. `Personal Wealth Policy Charter`: WHEN/THEN/BLOCK/APPROVER/METRIC, incluindo decisões permitidas, proibidas e condicionais.
5. `Strategy & Stress Book`: situação atual versus alternativas, matemática na mesma base, cenários de perda de renda ou de negociação e quedas simultâneas dos investimentos.
6. `Owner Action Register`: ações humanas de 30/90/365 dias, encaminhamentos a serviços profissionais e evidências de execução; é proibido marcar como concluído um plano que não foi executado.
7. `Review Scorecard`: revisões mensal, trimestral e anual, com a nova poupança real, as taxas, o patrimônio líquido, a lacuna de recursos para as metas e as mudanças de risco; premissas e realidade são mantidas separadas.

O host do Agente executa todas as pesquisas, explicações e trabalhos com arquivos; a Skill apenas define os métodos e as verificações. **Por padrão, não guarda os dados financeiros do usuário**, não configura ETFs automaticamente, não faz transferências, não declara impostos e não inicia serviços em segundo plano.

## Cenários concluídos nesta versão

- Cenário de salário: renda líquida de 20 mil CNY e 100 mil CNY de caixa pessoal (fictícios): 48 mil de reserva líquida, 52 mil não alocados; a política de metas financeiras tem prioridade sobre percentuais de investimento.
- Cenário de negociação transfronteiriça: lançamento mensal simulado de 60 mil USD, faixa de ganho mensal da corretora de 100 mil a 300 mil (fictícios); patrimônio líquido da corretora e tributação aplicável desconhecidos, mas ainda assim é possível entregar um **regime patrimonial condicional e um roteiro de ações**.
- Caso negativo: alocar o mesmo caixa em várias finalidades, afirmar o caixa investível exato sem verificar os impostos ou marcar uma ação como DONE sem ter sido executada precisa ser rejeitado pelo verificador.

As referências vêm de métodos públicos de planejamento: o planejamento em sete etapas do CFP, a ideia de metas do JPM e os três horizontes de uso do tempo do UBS; isto não é uma cópia dos modelos originais dessas instituições, nem há endosso delas. Trata-se de um método de trabalho profissional adaptado à situação de cada pessoa.

Consulte `docs/ARCHITECTURE_ALIGNMENT_v5.6.0.md` e `docs/TEST_REPORT_v5.6.md`. Os dois documentos respondem, respectivamente, se houve desvio da arquitetura original e quais testes reproduzíveis foram executados.
