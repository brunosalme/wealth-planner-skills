# v5.2 Memória financeira local opcional com consentimento — desenho, consentimento e modelo de ameaças

**Status:** Developer Preview; o comportamento em POSIX do Linux é coberto pelos testes locais. macOS e Windows estão especificados, mas NÃO foram testados de forma independente. Este utilitário de apoio opcional não é um Agente, um daemon de back-end, um agendador, uma integração com contas financeiras nem um armazenamento de dados hospedado.

## Contrato do produto

A Skill sempre pode ser usada sem memória. No primeiro uso, **não crie nem leia um perfil privado**. Um Agente hospedeiro pode oferecer persistência depois de concluir uma tarefa normal de planejamento; somente a aprovação do usuário libera cada operação. O host (e não este pacote) executa todas as ações de linha de comando, usando as permissões efetivamente disponíveis. O host não pode deduzir aprovação pela existência de um cofre, por um trecho do histórico de conversa, por uma flag `--consent-*` ou pelo checksum da prévia.

| Ação do usuário | Fluxo no host | Quem executa a operação | Permissão | Resultado |
|---|---|---|---|---|
| Fazer uma pergunta financeira pontual | Sem acesso à memória privada | Host + orientação da Skill | Tarefa normal | Nenhum cofre |
| Ativar a memória local | Explicar o escopo, o local de armazenamento e os riscos; pedir autorização antes da inicialização | Host invoca `init` | L2 explícito | Cofre criptografado, chave em pasta privada separada |
| Retomar o planejamento a partir de registros anteriores | Pedir permissão para acessar o cofre existente e ler um resumo mínimo | Host invoca `read` | L1 explícito a cada leitura | Fatos com data, avisos de desatualização |
| Propor novas observações/plano | Normalizar os fatos, verificar as evidências e a titularidade, pré-visualizar o JSON exato | Host invoca `preview` | L1 explícito | Prévia + `change_sha256`, sem gravação |
| Salvar novas observações/plano | Mostrar as alterações propostas e o digest, aguardar aprovação; usar a revisão esperada e o checksum | Host invoca `update` | L2 explícito a cada gravação | Incremento atômico de revisão |
| Comparar antigo/novo | Inspecionar dois instantâneos de revisão e explicar as *diferenças observadas* | Host invoca `compare` | L1 explícito | Lista de alterações, sem ação financeira automática |
| Corrigir/esquecer fatos | Explicar as consequências para os planos derivados e outros registros | Host invoca `forget`/`purge` | L2 explícito | Estado criptografado sobrescrito com redação |
| Remover o perfil local | Explicar o efeito e os limites da exclusão; confirmar o ID exato do perfil | Host invoca `delete` | L2 explícito | Apaga o cofre e a chave local correspondente |
| Exportar em JSON | Explicar o risco do texto puro; o usuário prepara um diretório privado de saída | Host invoca `export` | L1 + reconhecimento | Novo JSON em texto puro com modo 0600; nunca no repositório público |

**Impressão digital da prévia:** `change_sha256` faz o hash do ID do perfil, da revisão e do conteúdo normalizado das alterações. Ele **não é autenticação, nem assinatura, nem prova de aprovação humana, nem token secreto de autorização**. Serve para impedir a substituição acidental do conteúdo entre a prévia exibida e a atualização posterior. A atualização também verifica a revisão esperada, para evitar a sobrescrita silenciosa de edições concorrentes. Se a revisão mudar, faça nova prévia e nova aprovação.

## Minimização de dados e significado

- Quatro camadas lógicas ficam dentro de UM único bloco criptografado: `facts_current` (perfil e agregados mais recentes), `snapshots` (situação financeira passada), `plans` / `decisions` (justificativas curtas, premissas e aprovações), `events` (revisão, data/hora e campos alterados).
- Os campos da lista de permissões são: cidade/região/país declarados, situação familiar, tipo de renda e valores agregados realizados/brutos/líquidos, despesas básicas, ativos restritos, passivos, metas e preferência de risco. Todos os fatos incluem a data `as_of` e a `confidence`/`source_type`; os campos monetários exigem um código de moeda ISO, e o valor *recebido no banco* da PF é diferente do lucro da conta simulada da PF.
- **Não** são armazenados números de conta, identificadores fiscais, endereços exatos, senhas, chaves OAuth, ordens de corretora, feeds brutos de transações, números de seguridade social, documentos digitalizados nem extratos bancários completos. Os resumos em texto livre têm tamanho limitado e são filtrados contra segredos comuns, mas isso NÃO é uma prevenção de perda de dados (DLP) abrangente.
- Fatos financeiros verificados exigem um tipo de fonte verificada, uma referência revisada e a data da verificação; a ferramenta **não consegue** inspecionar o documento original. Campos informados pelo usuário continuam sendo informados pelo usuário ao serem retomados. Saldos, rendas e declarações de residência antigos são marcados como desatualizados para revisão; registros com data futura são sinalizados.
- Os valores monetários mantêm suas moedas originais: o cofre não soma CNY e USD em um único total nem aplica taxas de câmbio em silêncio.
- O host pode usar fatos recuperados em um novo plano apenas dentro do escopo autorizado pelo usuário; qualquer lei, preço, valor de conta ou dado macro ainda exige verificação independente e atual na fonte.

## Caminhos de armazenamento local e portabilidade

| Plataforma | Raiz do cofre criptografado | Diretório da chave |
|---|---|---|
| Linux | `${XDG_DATA_HOME:-~/.local/share}/wealth-planner-skill` | `${XDG_CONFIG_HOME:-~/.config}/wealth-planner-skill/private-keys` |
| macOS | `~/Library/Application Support/WealthPlannerSkill` | `~/Library/Preferences/WealthPlannerSkillKeys` |
| Windows | `%LOCALAPPDATA%\WealthPlannerSkill` | `%LOCALAPPDATA%\WealthPlannerSkillKeys` |

Dentro da raiz do cofre: `profiles/<id-pseudonimo>/vault.enc` e um arquivo de metadados de bloqueio. A chave de 32 bytes fica no diretório de chaves local separado, como `<id>.key`. Os caminhos de dados podem ser personalizados para duas pastas *distintas* e privadas (`--data-dir`, `--keys-dir`), mas são proibidos dentro de um repositório Git detectado ou por caminhos de link simbólico.

Codex e Claude Code só podem reutilizar os mesmos dados se AMBOS rodarem com acesso permitido exatamente aos mesmos diretórios de dados e de chaves do **mesmo usuário do sistema operacional**. Contêineres, usuários diferentes e ambientes de nuvem não compartilham esses arquivos automaticamente. O sistema nunca envia nem sincroniza cofres ou chaves por conta própria. Nenhum dado pessoal está incluído no ZIP público da Skill/release.

## Criptografia e limitações

- AES-256-GCM com um nonce aleatório novo de 12 bytes a cada gravação; texto cifrado autenticado e vínculo com os dados associados ao perfil. Chave local separada de 256 bits. Biblioteca de criptografia ausente leva a uma falha fechada.
- Diretórios configurados como 0700 e arquivos como 0600 nos hosts POSIX testados; verificação de propriedade e de links dos arquivos privados, defesa contra links simbólicos, substituição atômica, bloqueio de arquivo e verificação de revisão. A herança de ACL do sistema de arquivos do Windows **não é uma avaliação de segurança independente concluída**; revise a segurança da máquina de destino antes de guardar dados financeiros pessoais valiosos.
- A criptografia reduz o dano de copiar o arquivo `vault.enc` **sem a chave**, mas não protege contra um usuário do sistema operacional ou um host comprometido que consiga ler ambos, nem contra backups, snapshots do sistema de arquivos, swap, rastros de sessões de IA ou dados financeiros privados já colados em um chat na nuvem.
- A revogação/exclusão destrói apenas o cofre local vivo e a chave. O programa não consegue apagar remotamente exportações anteriores, backups antigos, conversas do host ou cópias em sistemas conectados. Os arquivos `.write.lock` e os diretórios de perfil vazios podem permanecer após a exclusão, para evitar mudanças inseguras no bloqueio concorrente; não contêm conteúdo financeiro, mas podem revelar que um perfil existiu.
- Não prometa uma destruição forense completa dos dados em SSDs, snapshots ou backups. Se necessário, considere a criptografia de disco e políticas privadas de backup.

## Invariantes testáveis e bloqueios

1. A execução padrão não cria armazenamento privado nem lê arquivos pessoais.
2. As flags de autorização são *afirmações de execução*; o fluxo de trabalho da Skill exige aprovação real do usuário antes de qualquer ação do host. Nenhum modelo consegue autenticar o consentimento apenas por esta CLI.
3. Sem fallback para texto puro; rejeita campos inesperados, dados malformados, chaves ausentes, permissões POSIX enfraquecidas, arquivos com link e caminhos Git.
4. Um segundo processo da CLI com acesso às mesmas raízes de dados/chaves autorizadas consegue ler o mesmo estado revisado. Não há sincronização implícita entre máquinas diferentes.
5. Dados do usuário desatualizados precisam de revisão; não são tratados como verificados e atuais. O host nunca deve promovê-los silenciosamente.
6. O digest da prévia aprovada e a revisão precisam coincidir com a atualização; atualizações conflitantes falham e devem ser revisadas de novo.
7. Esquecer/limpar remove os resumos derivados que possam revelar o campo esquecido; a exclusão completa remove o cofre e a chave locais. O usuário deve ser informado sobre esses limites.
8. Nenhum agendador em segundo plano, transferência monetária, negociação automática ou capacidade de declaração de impostos é habilitada pela memória.

**O E2E real no host continua NOT_TESTED** tanto para o Codex quanto para o Claude Code. Os testes independentes com subprocessos são apenas uma aproximação offline de portabilidade.
