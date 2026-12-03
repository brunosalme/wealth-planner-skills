# Wealth Planner 5.6.1: correção pontual do validador, não um novo Agente

O projeto atual é uma **Developer Preview com Skill em primeiro lugar**. O **plano original v0.4** é a única linha de base arquitetural. Este patch não afirma que os serviços de investimento ou de tributação estejam concluídos.

## Por que este patch existe

O `master_plan_quality.py` opcional da v5.6 aceitava um valor de enumeração de `balance_sheet.net_worth_status` ou de `fact_basis.asset_completeness` que não existia no esquema, e podia aceitar uma afirmação de conciliação mesmo com saldos desconhecidos. Um usuário não pode interpretar esse resultado de validação aprovado como patrimônio líquido verificado. Este patch aplica todo o esquema de dados incluído usando a biblioteca padrão do Python e, em seguida, verifica separadamente a veracidade entre campos. Os tipos de valor e de data, as palavras-chave de esquema não suportadas e as contradições entre fonte e permissão agora têm casos de regressão negativos.

O esquema do documento JSON **continua 5.6.0**, por compatibilidade com os planos DRAFT e CONDITIONAL válidos já existentes; a *versão da Skill* é **5.6.1**. Somente planos que afirmam conciliação completa ou aprovação do cliente têm exigências extras de proveniência: `fact_basis.reconciliation_reference` e `permissions.plan_approval_reference`, respectivamente. Essas strings **não são evidência verificada de forma independente nem consentimento autenticado**.

## Kit de avaliação incluído, não um experimento concluído

- Lista de verificação de aceitação em host real, para os clientes reais Codex e Claude Code.
- Protocolo humano de avaliação cega, com o mesmo modelo, comparando Skill versus IA comum, e um sumarizador opcional de notas.
- Notas de exemplo deliberadamente fabricadas para testar a agregação. **Não há resultado pareado real de modelo** e ainda não há evidência de que a Skill supere uma IA comum.

## Arquitetura existente preservada

A entrevista profissional, a avaliação de fontes, a identificação de problemas em múltiplas jurisdições, o diagnóstico de fluxo de caixa, a conciliação de titularidade, as políticas patrimoniais planejadas, o acompanhamento humano de ações de 30/90/365 dias e a memória com consentimento permanecem inalterados. O host realiza a pesquisa e usa as ferramentas; a Skill fornece os métodos e a validação determinística opcional. Não há negociação autônoma nem execução tributária, nenhum novo servidor e nenhum armazenamento não autorizado de dados financeiros.
