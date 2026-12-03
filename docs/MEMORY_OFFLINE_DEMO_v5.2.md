# Demonstração offline da memória local da v5.2 entre processos (**dados totalmente fictícios**)

**Forma de teste:** uma única pasta privada temporária, com várias inicializações consecutivas de processos Python independentes da CLI, simulando sessões diferentes acessando o mesmo arquivo. `--consent-*` representa aqui apenas uma **aprovação simulada de teste**, e não uma autorização de um usuário real; nenhuma informação real de usuário, conta ou conexão externa foi usada.

| Passo | Comando da CLI | Resultado observado |
|---|---|---|
| 1 | `status` | `initialized = false`; sem memória, pois não houve consentimento |
| 2 | `init` | Após a aprovação de teste, cria o cofre criptografado + chave independente |
| 3 | `preview` | Não modifica o arquivo; gera a impressão digital de alteração em SHA256 |
| 4 | `update` | Par impressão digital + revisão 0, grava a revisão **1** |
| 5 | `read` em processo independente | Lê a renda mensal fictícia de Shenzhen, **¥20.000**; a fonte continua `user_reported` |
| 6 | Segundo `preview` / `update` | Nova renda de **¥30.000**, revisão **2** |
| 7 | `compare --old-revision 1 --new-revision 2` | **1** campo alterado, `¥20.000 → ¥30.000`, sem nenhuma ação financeira |
| 8 | `delete` | Apaga o cofre criptografado local e a chave; um novo `status` retorna false |

**Resultado:** dois comandos locais independentes conseguem salvar e restaurar o estado financeiro usando o mesmo cofre/chave do mesmo usuário do sistema operacional; a aprovação simulada, a impressão digital das alterações, a verificação de versão e a exclusão funcionaram corretamente. **Isso não comprova que o fluxo real de autorização do host Codex/Claude foi aprovado em testes de aceitação, nem que os dados podem ser compartilhados automaticamente entre ambientes de nuvem.**
