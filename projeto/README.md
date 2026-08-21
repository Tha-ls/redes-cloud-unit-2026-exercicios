# Projeto Integrador — Dossiê de Infraestrutura da Conecta Agreste

**Disciplina:** Redes e Cloud Computing (`F105414`) — UNIT 2026/2
**Formato:** equipes de 3 a 4 · 7 marcos · entregue por pull request

---

## O cliente

A **Conecta Agreste** é uma distribuidora de medicamentos e produtos de saúde que
atende farmácias independentes no interior de Pernambuco. Empresa fictícia, com
requisitos realistas.

```
  MATRIZ — RECIFE                       240 colaboradores no total
  ┌──────────────────────────────┐      operacao 06h as 22h, seg a sab
  │ diretoria, comercial,        │
  │ financeiro, TI, ERP,         │      88 colaboradores
  │ faturamento                  │      1 link dedicado + 1 link de backup
  └──────────────┬───────────────┘
                 │
     ┌───────────┼───────────┐
     ▼           ▼           ▼
 ┌────────┐ ┌─────────┐ ┌──────────┐   CENTROS DE DISTRIBUICAO
 │CARUARU │ │PETROLINA│ │GARANHUNS │   separacao, conferencia, expedicao
 │  52    │ │   38    │ │   22     │   coletores de codigo de barras
 │ pessoas│ │ pessoas │ │ pessoas  │   balanca e impressora de etiqueta
 └────────┘ └─────────┘ └──────────┘   link de operadora local
                 │
                 ▼
       40 VENDEDORES EM CAMPO
       tablet, rede movel, visita a farmacias
       registram pedido no local, sincronizam quando ha sinal
```

### O que a empresa usa hoje

| Sistema | Onde roda | Quem usa |
|---|---|---|
| ERP (pedidos, estoque, faturamento) | servidor físico na matriz | matriz e os três centros |
| Aplicativo de pedidos em campo | tablet dos vendedores, sincroniza com o ERP | 40 vendedores |
| Coletores de código de barras | rede sem fio de cada centro | separação e expedição |
| Emissão de nota fiscal | serviço da Receita, pela internet | faturamento |
| Telefonia | VoIP, todas as unidades | todos |
| Arquivos e backup | servidor de arquivos na matriz | matriz |
| E-mail | serviço em nuvem já contratado | todos |

### Os problemas que motivaram a contratação

Cinco problemas relatados pela empresa. Eles são a origem de todos os requisitos
do projeto, e o dossiê precisa responder a cada um.

**P1 — Quando o link da matriz cai, os três centros param.** O ERP está na matriz.
Sem ERP não há separação, não há nota fiscal e não há expedição. Aconteceu quatro
vezes no último ano, a mais longa de 6 horas.

**P2 — A rede sem fio dos centros de distribuição falha em áreas do galpão.** Os
coletores perdem conexão no fundo do estoque e a conferência tem de ser refeita.

**P3 — Ninguém sabe qual endereço IP é de quê.** Não há documentação. As faixas
foram sendo criadas conforme a necessidade, e há sobreposição entre duas unidades —
o que impede que elas se enxerguem.

**P4 — O vendedor em campo não consegue sincronizar em boa parte do interior.** O
aplicativo espera rede estável e falha quando o sinal oscila.

**P5 — Não há monitoração.** A empresa descobre que caiu quando alguém liga
reclamando. O tempo até a descoberta é maior que o tempo de reparo.

### Restrições declaradas pelo cliente

| Restrição | Consequência para o projeto |
|---|---|
| Orçamento de infraestrutura limitado; a empresa é de médio porte | soluções precisam ter custo estimado e justificado |
| A operação não pode parar mais de 1h em horário comercial | requisito de disponibilidade e de contingência |
| O ERP é de fornecedor externo e roda em Linux, sem versão SaaS | limita o que pode ser migrado, e como |
| Nota fiscal eletrônica depende de acesso à internet | dependência externa que precisa constar do plano |
| A equipe de TI tem 3 pessoas, nenhuma dedicada a redes | soluções complexas de operar são inviáveis, e isso conta |
| Dados de farmácias clientes e de colaboradores | LGPD entra na aula 38 e no M5 |

⚠️ **A restrição da equipe de TI é a que mais separa dossiês bons de dossiês
bonitos.** Uma arquitetura excelente que exige quatro especialistas para operar é
uma proposta ruim para esta empresa. Isso será cobrado no critério de
justificativa.

---

## Os sete marcos

Cada marco é um pull request no repositório de exercícios, título
`[Projeto MN] Nome da Equipe`, dentro de `projeto/<nome-da-equipe>/`.

### M1 — Levantamento e plano de endereçamento · aula 10 · 15%

| Artefato | Conteúdo |
|---|---|
| Inventário de sites e requisitos | por unidade: pessoas, dispositivos, serviços, horário, criticidade |
| Requisitos não funcionais | disponibilidade, latência tolerável, crescimento previsto em 3 anos |
| Plano de endereçamento | faixas por unidade e por finalidade, com **VLSM** e memória de cálculo |
| Documentação de IPAM | tabela consultável: faixa, finalidade, gateway, faixa de DHCP, reservas |
| Resposta ao P3 | como a sobreposição atual será resolvida, e o que quebra durante a transição |

O plano de endereçamento precisa **sobrar espaço**, e o quanto sobra precisa ser
justificado com o crescimento previsto. Faixa dimensionada exatamente para hoje é
erro de projeto: a primeira contratação de dez pessoas obriga a refazer tudo.

**Contagem obrigatória:** dispositivos, não pessoas. Cada colaborador da matriz tem
computador e telefone VoIP; cada separador tem coletor; há impressoras, balanças,
pontos de acesso sem fio, câmeras e os próprios equipamentos de rede. A conta que
para em "88 pessoas na matriz" subdimensiona a faixa em mais de duas vezes.

### M2 — Matriz de fluxos e análise de tráfego · aula 15 · 10%

| Artefato | Conteúdo |
|---|---|
| Matriz de fluxos | origem, destino, protocolo, porta, direção, volume estimado, criticidade |
| Captura analisada | um arquivo `.pcap` da própria máquina, com a leitura comentada |
| Análise de uma sessão TCP | do *handshake* ao encerramento, com números da captura |
| Resolução de nome analisada | uma consulta DNS completa, com os registros retornados |
| Sessão TLS analisada | o que é visível e o que não é, com evidência da captura |

O `.pcap` é capturado pela equipe, na própria máquina, com tráfego próprio. Não se
captura tráfego de rede compartilhada nem de terceiro.

A matriz de fluxos é o artefato que **todo o resto usa**: o M3 dimensiona os
enlaces a partir dela, o M4 escreve as regras de firewall a partir dela, o M5
decide o que migra a partir dela. Matriz malfeita se paga com retrabalho em três
marcos.

### M3 — Topologia e roteamento · aula 20 · 20%

| Artefato | Conteúdo |
|---|---|
| Topologia física | diagrama por unidade: equipamentos, enlaces, portas, meios |
| Topologia lógica | VLANs por finalidade, com a justificativa de cada segmento |
| Projeto de roteamento | rotas entre unidades, protocolo escolhido, e **por que** ele e não outro |
| Simulação funcional | topologia no Packet Tracer ou GNS3, com teste de conectividade e evidência |
| Dimensionamento dos enlaces | banda por unidade, derivada da matriz do M2 |
| Resposta ao P2 | projeto da rede sem fio dos galpões: posicionamento, canais, sobreposição |

A escolha do protocolo de roteamento precisa de argumento **desta rede** — quatro
sites, poucos roteadores, equipe pequena. "OSPF porque é o mais usado" não é
justificativa; "estático porque são quatro sites, a topologia é estável e a equipe
de três pessoas não opera um protocolo dinâmico" é. O contrário também vale, com o
argumento adequado.

### M4 — Segurança, acesso remoto e monitoração · aula 25 · 15%

| Artefato | Conteúdo |
|---|---|
| Zonas de confiança | quais são, o que fica em cada uma, e o que atravessa |
| Regras de filtragem | tabela derivada da matriz do M2, com a política padrão declarada |
| Acesso remoto | solução para o vendedor em campo e para a equipe de TI, com o mecanismo escolhido |
| Plano de monitoração | o que se mede, com que frequência, qual limite dispara alerta, quem recebe |
| Resposta ao P5 | tempo até a descoberta de uma falha, antes e depois |
| Procedimento de diagnóstico | roteiro para os três incidentes mais prováveis |

A política padrão precisa estar escrita: **negar por omissão** ou **permitir por
omissão**. Conjunto de regras sem política padrão declarada é ambíguo, e a
ambiguidade é onde as brechas vivem.

O plano de monitoração precisa ter **limites numéricos**. "Monitorar a latência" não
é plano; "alertar quando a latência média para a matriz passar de 80 ms por mais de
5 minutos, notificando o plantão por mensagem" é.

### M5 — Arquitetura em nuvem · aula 35 · 20%

| Artefato | Conteúdo |
|---|---|
| Decisão de migração | o que vai para a nuvem, o que fica local, e a razão de cada caso |
| Modelo de serviço por carga | IaaS, PaaS ou SaaS para cada sistema, com a justificativa |
| Modelo de entrega | público, privado, híbrido ou multinuvem, com o critério |
| Arquitetura de rede na nuvem | VPC, sub-redes, rotas, grupos de segurança, conexão com as unidades |
| Projeto de resiliência | zonas, o que sobrevive a quê, e o raio de falha de cada componente |
| Elasticidade | o que escala, com que gatilho, e o que **não** escala |
| Resposta ao P1 | como os centros continuam operando quando o link da matriz cai |
| Responsabilidade compartilhada | quadro do que é do provedor e do que continua sendo da empresa |

⚠️ **"Migrar tudo" é uma resposta reprovável**, e o motivo está nas restrições: o
ERP é de fornecedor externo, sem versão SaaS, e a separação no galpão não pode
depender de link de internet para funcionar. Uma decisão de migração que não deixa
**nada** local não leu o cliente.

O contrário também vale: "não migrar nada" ignora o P1, que é o problema mais caro
da empresa.

### M6 — Custo, SLA e contingência · aula 39 · 15%

| Artefato | Conteúdo |
|---|---|
| Estimativa de custo | mensal e em 36 meses, com a fonte de cada número |
| Comparação | manter local × migrar, com os dois cenários calculados |
| Custo por transação | quanto custa processar um pedido, na arquitetura proposta |
| SLA proposto | disponibilidade prometida por serviço, com o SLI que a mede |
| Análise do SLA do provedor | o que o provedor promete, o que exclui, e qual a compensação |
| Plano de contingência | por cenário de falha: RTO, RPO, procedimento, responsável |
| Teste do plano | como a empresa verifica que o plano funciona, sem esperar o desastre |

O SLA proposto precisa ser **coerente com a arquitetura do M5**. Prometer 99,9% com
componente único e sem redundância é promessa que a topologia não sustenta — e a
verificação dessa coerência é parte da avaliação.

A estimativa de custo precisa citar a fonte: a calculadora do provedor, o preço de
tabela, o orçamento de operadora. Número sem fonte não conta.

### M7 — Apresentação · aula 40 · 5%

15 minutos por equipe, mais 5 de perguntas. A apresentação é feita para o papel de
**diretoria da empresa**, não para a turma: o público decide sobre orçamento e não
conhece os termos técnicos.

Estrutura sugerida:

```
2 min   o problema, na linguagem do cliente
3 min   o que se propoe, em um diagrama
3 min   como isso resolve P1 a P5
2 min   quanto custa e o que se promete
3 min   o que acontece quando falha
2 min   o que ficou de fora, e por que
```

O último item é obrigatório. Toda proposta deixa coisa de fora, e uma que finge não
ter limite perde credibilidade justamente onde tenta ganhar.

---

## O dossiê final

O documento entregue aos preceptores do Porto Digital reúne os seis marcos revisados,
com esta estrutura:

```
dossie/
├── 00-resumo-executivo.md      1 pagina, para quem decide
├── 01-levantamento.md          M1: requisitos e enderecamento
├── 02-fluxos.md                M2: matriz e analise de trafego
├── 03-topologia.md             M3: rede e roteamento
├── 04-seguranca.md             M4: zonas, filtros, acesso, monitoracao
├── 05-nuvem.md                 M5: arquitetura em nuvem
├── 06-custo-sla-contingencia.md M6
├── 07-o-que-ficou-de-fora.md   limites, riscos aceitos, proximos passos
├── diagramas/
└── evidencias/                 capturas, simulacoes, testes
```

### O resumo executivo

Uma página, e é a única que se tem garantia de que será lida por inteiro. Responde
cinco perguntas, nesta ordem:

| # | Pergunta |
|---|---|
| 1 | Qual é o problema, em duas frases, sem termo técnico |
| 2 | O que se propõe, em um diagrama e um parágrafo |
| 3 | Quanto custa: implantação e mensal |
| 4 | O que se promete: disponibilidade, e o que acontece quando não se cumpre |
| 5 | O que ficou de fora, e o risco que permanece |

---

## Rubrica de cada marco

| Critério | Pontos | O que se avalia |
|---|---|---|
| **Corretude técnica** | 35 | os cálculos fecham, os protocolos são adequados, a topologia funciona |
| **Justificativa das decisões** | 30 | cada escolha tem razão ligada ao cliente, **com o custo declarado** |
| **Completude** | 25 | responde a todos os itens do marco, e aos problemas P1–P5 pertinentes |
| **Clareza do artefato** | 10 | diagramas legíveis, tabelas consultáveis, texto que o cliente entende |

### Sobre o critério de justificativa

É o critério que mais separa entregas, e o que mais causa surpresa na primeira
correção. Na faixa mais alta, a justificativa faz quatro coisas:

```
1  liga a escolha a um requisito ou problema do cliente
2  declara o que a escolha CUSTA - dinheiro, complexidade, operacao
3  menciona a alternativa considerada e por que foi recusada
4  reconhece o risco que permanece
```

Uma decisão que faz as quatro coisas em três linhas vale mais que três páginas de
descrição do que foi feito.

---

## Regras de entrega

| Regra | Detalhe |
|---|---|
| Formato | Markdown no repositório; diagramas em PNG ou SVG, legíveis |
| Título do PR | `[Projeto MN] Nome da Equipe` |
| Prazo | véspera da aula do marco, 23h59 |
| Atraso | até 7 dias, −20 pontos; acima disso, marco não entregue |
| Evidência | simulação e captura precisam de arquivo, não só de imagem |

### Regras não negociáveis

**Nenhum dado real de empresa real.** A Conecta Agreste é fictícia, e todo endereço,
nome e número do dossiê é inventado. Se a equipe usar uma empresa real como
referência de porte, isso vai numa nota, sem identificá-la.

**Nenhuma captura de rede de terceiro.** O `.pcap` do M2 é da própria máquina, com
tráfego próprio. Capturar tráfego de rede compartilhada — da universidade, de café,
de empresa — sem autorização expressa é ilícito, e a entrega é zerada.

**Nenhum segredo versionado.** Chave de acesso à nuvem, credencial, arquivo `.pem`,
`.env`, `terraform.tfstate`. O CI bloqueia o pull request, e o histórico do Git
preserva o conteúdo mesmo depois de o arquivo ser removido — a correção é rotacionar
a chave, tratando-a como comprometida.

**Números com fonte.** Preço, banda, latência, consumo. Número sem fonte não conta
no critério de corretude.

**Nada de dossiê genérico.** Um documento que serviria para qualquer empresa não
serve para esta. O corretor procura, em cada seção, a frase que só faria sentido
para a Conecta Agreste.
