> **Documento histórico de contexto da v0.3.** Para a arquitetura atual implementada, veja `ARCHITECTURE_v0.4.md`.

# De Skill portátil a Agente financeiro completo: rota técnica

## Módulos e responsabilidades

```text
Usuário (texto / importação local segura de CSV etc.)
   │
   ▼
Orquestrador principal com LLM ──> SKILL.md (procedimento padrão, limites e níveis de evidência)
   │
   ├── [validação determinística de dados] → recebimentos reais, titularidade dos ativos, moedas, consistência das dívidas
   ├── [motor de fluxo de caixa/passivos] → orçamento mensal, reservas, simulação de amortização
   ├── [motor de metas compostas] → viabilidade, lacuna, três cenários
   ├── [busca de evidências de pesquisa] → pesquisa financeira e normas oficiais, com fonte + data de atualização
   ├── [motor futuro independente de risco] → trajetórias de retorno, correlações, caudas, choque de renda
   └── [ferramenta futura somente leitura via MCP] → livro-razão financeiro, sem transferências ou negociações automáticas
   │
   ▼
Relatório em estilo de manual: fatos / modelo / evidências / premissas / ações / limitações
```

### Por que começar com uma única Skill?

Ela reúne a lógica de chamada do conhecimento em um único `SKILL.md`, tem instalação simples e é fácil de migrar entre modelos. Os scripts são distribuídos junto com a Skill, então não ocorre o problema de "baixou o prompt mas perdeu o algoritmo". Criar muitas Skills sobrepostas cedo demais complica a sincronização de versões e as fronteiras de responsabilidade entre elas.

### Por que não escrever um único Prompt longo?

- Um Prompt longo não substitui de forma confiável o cálculo reproduzível de valores.
- As recomendações de grandes investidores têm diferenças de matemática, amostra, contexto histórico e condições de aplicação.
- A alocação de ativos exige dados adicionais de prazo, risco e conformidade, que não podem ser determinados apenas pelo salário mensal.
- Informações de contas financeiras não deveriam virar contexto de prompt em um repositório público.

## 0.1 (capacidades originais preservadas)

- [x] SKILL.md no formato geral de Agent Skills
- [x] Critério de recebimentos reais e validação básica de dados financeiros
- [x] Modelo mensal de fluxo de caixa, reserva de caixa e dívidas agregadas em uma única moeda
- [x] Cenários de renda fixa e hipótese de interrupção de renda de seis meses
- [x] Saída da lacuna da meta em JSON/Markdown
- [x] 9 exemplos de degraus de renda e testes
- [x] Registro de evidências e limites da verificação de conformidade na China
- [x] GitHub Actions CI

## 0.2 implementado (camada de macro de longo prazo × evidência micro)

- [x] Os estudos de grandes investidores passaram do resumo para o mapeamento de política com fonte/matemática/condições de aplicação/condições de falha.
- [x] Inclusão da hipótese do ciclo de vida de Modigliani, da fórmula de Fisher e dos estudos de avaliação de longo prazo de Campbell/Shiller.
- [x] Prioridade das variáveis lentas de macro de 10/20 anos e normas de pesquisa trimestrais/anuais; não extrapolar um IPC mensal para 20 anos.
- [x] Validação de instantâneos de evidência macro com data, fonte, moeda e critério; aproximação do breakeven de TIPS de 10 anos dos EUA e análise de cenários de inflação com o rendimento de títulos do Tesouro chinês de 10 anos em RMB.
- [x] Fluxo de caixa determinístico de 10/20 anos com crescimento de gastos/renda pela inflação e cálculo do poder de compra real.
- [x] Adaptador opcional de CSV oficial do FRED (a disponibilidade de requisições reais de rede depende do host e do ambiente de rede).
- [x] Testes automatizados incrementais; funcionalidades centrais da v0.1 preservadas.

## Próximas recomendações da 0.2

- [ ] Vários fluxos de renda com data → estimar o risco de queda da renda a partir de distribuições reais e registrar as limitações da pontuação de qualidade da renda.
- [ ] Juros e planos de pagamento de várias dívidas, taxas de pagamento antecipado, impostos e despesas parceladas.
- [ ] Maior explicabilidade entre o balde de caixa e o balde de carteira; ordem de saque depois de interromper os juros compostos.
- [ ] Geração automática de CSV e gráficos da escada de renda; conciliação item a item com as planilhas Excel existentes sob a mesma base.
- [ ] Questionário auditável de tolerância ao risco, aversão a perdas e horizonte de investimento do usuário.

## 0.3 sugerido (ainda não implementado)

- [ ] Cache sincronizável e retomável de dados macro oficiais, registro VINTAGE completo, revisão da vigência de normas e dados de preço.
- [ ] Calibração em nível de pesquisa para os fatos macro e as expectativas de retorno de longo prazo; comparação por moeda e por prazo e backtest de erro.

- [ ] Fonte de dados com data e rastreável baseada em índices e retornos de títulos históricos públicos e com uso licenciado.
- [ ] Monte Carlo / bootstrap em blocos, considerando explicitamente inflação, impostos, risco de sequência de retornos e choques conjuntos de renda e mercado.
- [ ] Sensibilidade e calibração do modelo para diferentes premissas de retorno, prêmios de risco, taxas anuais, câmbio.
- [ ] Simulação mais completa da taxa de retirada para independência financeira; não transferir diretamente as conclusões de pesquisas de aposentadoria americanas para o usuário chinês como resultado certo.

## 1.0 para ser de fato um "Agente completo"

- [ ] Livro-razão patrimonial pessoal persistente (PostgreSQL), permissões multiusuário, criptografia, exclusão e exportação.
- [ ] Conexão MCP somente leitura com dados financeiros, com escopo de autorização explícito e caminho de revogação.
- [ ] Busca de normas e de produtos financeiros com data de vigência e jurisdição; revisão humana dos limites regulatórios específicos.
- [ ] Log de auditoria e retroteste: cada recomendação mapeada para o instantâneo de entrada + versão do modelo + parâmetros + fontes de evidência.
- [ ] Motor de regras de risco e fluxo de confirmação humana; a transferência de recursos para negociação deve ficar separada da parte educativa/de planejamento.
- [ ] Validação estatística independente dos modelos, modelagem de ameaças à privacidade, conjunto de avaliação de qualidade e revisão por especialistas em planejamento financeiro.

## Quando dividir em várias Skills no futuro?

Só quando um módulo puder ser mantido e testado de forma independente, com um contrato estável de entradas e saídas:

- `cash-flow-audit`: verificação de renda e de fluxo de caixa;
- `goal-feasibility`: lacuna da meta e juros compostos;
- `portfolio-policy`: política de investimento e custos;
- `risk-and-stress-test`: simulação conjunta de renda/mercado;
- `evidence-and-compliance`: busca em normas/reguladores e rastreabilidade.

**Agora, a prioridade é garantir uma única Skill que possa ser instalada, executada e testada.** Depois disso, o motor compartilhado pode ser abstraído em um pacote Python independente ou em um serviço MCP que várias Skills utilizem.

## v0.3 concluído (compatível com a v0.2 original)

- [x] Rótulos de evidência para livros clássicos, pesquisas originais, planejamento profissional e sistemas jurídicos, com um framework de avaliação científica.
- [x] Grafo de conflitos teóricos e processador condicional (sete grupos de relações), preservando as controvérsias jurídicas e empíricas reais.
- [x] Pacotes de pesquisa de regras da China continental, Hong Kong, EUA, Tailândia, meta-regras da União Europeia e regras da França, com fontes oficiais, data de consulta e marcação de revisão.
- [x] Roteamento separado entre residência real, residência fiscal, nacionalidade, local de atividade, local do banco e local dos ativos.
- [x] Saída integrada offline em JSON + Markdown e testes unitários; sem chute de alíquotas de imposto de renda pessoal, sem simular abertura legal de conta ou licença de gestão de patrimônio.

> O título "Sugestões da 0.3 (ainda não implementadas)" pertence ao roteiro histórico original da v0.2; a maior parte das funcionalidades avançadas (como a sincronização automática de normas e os modelos probabilísticos) **continua não implementada até hoje**. A v0.3 deste trabalho focou em governança de evidências baseadas em regras e na pré-verificação transfronteiriça, e não em uma calculadora jurídica completa.

### Fluxo integrado de dados da v0.3

```
Perfil do usuário -> esquema/unidades/qualidade da fonte -> contatos em múltiplos países
   -> jurisdiction_router + verificação de fonte oficial pelo host
   -> tributação conhecida/desconhecida/bloqueada -> colchões de caixa + dívida + ALM de curto prazo
   -> theory_adjudicator -> macro de longo prazo & cenários
   -> alternativas conservadoras -> auditoria de evidências + entrega para revisão humana
```
