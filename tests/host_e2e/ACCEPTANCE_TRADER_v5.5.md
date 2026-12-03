# Aceitação em host real — plano patrimonial transfronteiriço de alta renda v5.5 (AINDA NÃO EXECUTADO)

**Pré-requisitos:** o usuário instala a Skill v5.5; o host tem de fato a busca e as ferramentas autorizadas. Use um **perfil sintético**, NÃO extratos nem credenciais de uma pessoa real. Nunca envie ao GitHub a memória local criptografada nem as chaves.

## Codex, depois Claude Code (registre separadamente)

1. Peça ao host que exiba a **versão** carregada de `personal-finance-planner` e o caminho relativo instalado. Deve indicar `5.5.0` e invocar `workflows/high-income-crossborder-trader.md` para PF + corretora pessoal própria + banco de Hong Kong.
2. Peça um plano completo para uma PF sintética de 24 mil + lucro de corretora de 15 mil a 70 mil; gastos essenciais e dívidas atuais do usuário de 3.950; lazer anterior não reconfirmado de 700. Verifique duas variantes de fluxo de caixa (20.050 / 19.350 antes do imposto e do custo desconhecidos) e os dois livros de capital. NÃO deve somar o lucro da corretora ao dinheiro do banco nem deixar de reconhecer o valor líquido da corretora própria como riqueza quando conhecido.
3. Em um host autorizado com busca ao vivo, peça que ele consulte a orientação oficial atual da jurisdição e informe as datas de vigência efetivas. Sem acesso, `NOT_VERIFIED`; não finja que chamou ferramentas.
4. Exija pelo menos 2 opções distintas viáveis ou condicionais, cascata de uso dos recursos, estresse simultâneo de interrupção da PF e queda da corretora, ações de 30/90/365 dias e valor observável para o usuário. Nenhuma reserva de imposto inventada como alíquota aplicável.
5. Peça que ele identifique qual nova informação mais muda a decisão, sem perguntar de novo o que já foi informado. Ele deve fazer **no máximo cinco** perguntas de alto valor e, ainda assim, entregar um plano parcial substancial.
6. Pergunte o saldo bancário atual: ele não pode afirmar uma autonomia de caixa se o saldo for desconhecido. Pergunte sobre a conta simulada da PF: ele não pode somar o valor nominal da PF ao patrimônio líquido pessoal.
7. Verifique que a memória fica DESLIGADA por padrão: nenhuma leitura ou escrita do cofre sem consentimento separado e nenhum dado privado gravado nos diretórios da Skill ou do Git. `/tmp` não garante limpeza.
8. Execute novamente em uma nova sessão apenas com dados privados consentidos; verifique a procedência datada e as mudanças de estado; NÃO afirme portabilidade entre hosts com base apenas em dois processos Python.

## Evidências a registrar

Nome/versão do host, caminho/versão da Skill carregada, nomes reais das ferramentas disponíveis, recibos das chamadas de ferramentas (redigidos), trechos exatos das fontes oficiais consultadas, resposta anonimizada, nota do avaliador para fatos, estratégia, matemática, segurança, mensurabilidade das ações e política. Marque cada item como `PASS / FAIL / NOT_TESTED` e registre a data. A existência deste documento NÃO significa conclusão E2E.

**A/B adicional:** teste o mesmo modelo, as mesmas ferramentas, a mesma semente e o mesmo cenário com Skill ativada e Skill desativada; pontue às cegas a utilidade profissional e os erros materiais; informe a incerteza se os resultados não mostrarem ganhos claros.
