# 🌐 Exercícios — Redes e Cloud Computing

**UNIT 2026** · Disciplina `F105414` · Prof. Petros Barreto
**80h** — 40 aulas de 2h · 3º período

Este é o repositório **público** da disciplina. Aqui ficam as listas semanais, a
especificação do projeto **Conecta Agreste** e a validação automática dos pull
requests.

> Os **slides** ficam em repositório separado. O link é distribuído em sala e no
> ambiente virtual.

---

## 🚀 Começando (uma vez no semestre)

```bash
# 1. Faca FORK deste repositorio (botao "Fork" no topo)

# 2. Clone o SEU fork
git clone https://github.com/SEU-USUARIO/redes-cloud-unit-2026-exercicios.git
cd redes-cloud-unit-2026-exercicios

# 3. Aponte para o repositorio original, para receber as listas novas
git remote add upstream \
  https://github.com/petrosbarreto/redes-cloud-unit-2026-exercicios.git
```

### Antes de cada lista nova, atualize seu fork

```bash
git switch main
git pull upstream main
git push origin main
```

---

## 📤 Entregando uma lista

```bash
git switch main && git pull upstream main
git switch -c aula07

# resolva dentro de exercicios/aula07/

git add exercicios/aula07
git commit -m "Aula 07: plano de enderecamento com VLSM"
git push -u origin aula07

# abra o Pull Request com o titulo EXATO:
#   [Aula 07] Seu Nome Completo
```

⚠️ **PR com título fora do padrão não é corrigido.** O formato é
`[Aula NN] Nome Completo` — colchetes, número com **dois dígitos**, nome como consta
na chamada. Para o projeto: `[Projeto M3] Nome da Equipe`.

### 🤖 Validação automática

| Verificação | Se falhar |
|---|---|
| Presença de `RESPOSTAS.md` na pasta alterada | ❌ comentário pedindo o arquivo |
| Título do PR no padrão | ⚠️ aviso |
| **Segredo ou credencial versionada** | ❌ **bloqueia o PR** |
| Arquivo acima de 25 MB | ❌ **bloqueia o PR** |

O resultado sai em cerca de um minuto. Corrija e dê **push no mesmo branch** — a
validação roda de novo.

---

## 🔴 Três regras que zeram a entrega

**Captura de pacote é sempre da própria máquina, com tráfego próprio.**
Capturar tráfego de rede compartilhada — da universidade, de café, de empresa — sem
autorização expressa é ilícito. O `.pcap` das listas e do M2 é do seu computador,
com o seu tráfego.

**Nenhum segredo versionado.**
Chave `.pem`, credencial de nuvem, `.env`, `terraform.tfstate`, arquivo de
configuração de VPN com chave embutida. O CI bloqueia o PR — e remover o arquivo
depois **não resolve**: o histórico do Git preserva o conteúdo, e este repositório é
público. A correção é rotacionar a chave, tratando-a como comprometida.

**Nenhum dado real de empresa real no projeto.**
A Conecta Agreste é fictícia. Endereço, nome, número e topologia são inventados. Se
uma empresa real foi usada como referência de porte, isso vai numa nota, sem
identificá-la.

---

## 📂 Estrutura de cada entrega

```
exercicios/aulaNN/
├── RESPOSTAS.md          # respostas escritas, saidas de comando, analises
├── capturas/             # .pcap quando a lista pedir
├── topologias/           # arquivos do Packet Tracer ou GNS3
└── diagramas/            # PNG ou SVG
```

**Regras não negociáveis:**

1. `RESPOSTAS.md` com as seções nomeadas **como no enunciado** (`## Parte A`, `### A1`).
2. **Saída de comando é copiada, não descrita.** "Deu 12 saltos" não é evidência; o
   bloco com a saída completa é.
3. Diagrama precisa ser legível na tela — texto pequeno demais conta como ausente.
4. Número precisa de fonte: calculadora do provedor, preço de tabela, medição própria.

---

## 📊 Rubrica padrão de todas as listas

| Critério | Pontos | O que se avalia |
|---|---|---|
| **Corretude técnica** | 35 | os cálculos fecham, os conceitos estão certos, a saída confirma |
| **Justificativa das decisões** | 30 | cada escolha tem razão, **com o custo declarado** |
| **Completude** | 25 | todos os itens respondidos, com evidência |
| **Clareza e organização** | 10 | tabelas consultáveis, diagramas legíveis |

### Prazos

| | |
|---|---|
| Entrega | até a **véspera** da aula seguinte, 23h59 |
| Atraso de até 7 dias | −20 pontos |
| Atraso acima de 7 dias | não corrigido (conta como descartada) |

A nota de listas é a média das entregas, **descartando as duas piores de cada
unidade**.

---

## 🧮 Composição da nota

O plano de ensino determina que **50% da nota da UP2 vem da avaliação dos projetos
pelos preceptores e mentores do Porto Digital**.

### UP1 — aulas 01 a 20

| Instrumento | Peso |
|---|---|
| Prova escrita | 40% |
| Listas das aulas 01–20 | 35% |
| Marcos M1, M2 e M3 | 25% |

### UP2 — aulas 21 a 40

| Instrumento | Peso |
|---|---|
| **Projeto avaliado pelos preceptores do Porto Digital** | **50%** |
| Listas das aulas 21–40 | 20% |
| Marcos M4, M5 e M6 | 20% |
| Seminário e resenha | 10% |

---

## 🛠️ Projeto Integrador: Dossiê de Infraestrutura da Conecta Agreste

Uma distribuidora de medicamentos fictícia, com matriz no Recife e três centros de
distribuição no interior de Pernambuco. A turma projeta a rede e a arquitetura em
nuvem, e entrega o **dossiê** que uma consultoria entregaria ao cliente.

Especificação completa em [`projeto/README.md`](projeto/README.md).

| Marco | Aula | Entrega | Peso |
|---|---|---|---|
| M1 | 10 | levantamento e plano de endereçamento com VLSM | 15% |
| M2 | 15 | matriz de fluxos e análise de tráfego capturado | 10% |
| M3 | 20 | topologia, interconexão e projeto de roteamento | 20% |
| M4 | 25 | segmentação, segurança, acesso remoto, monitoração | 15% |
| M5 | 35 | arquitetura em nuvem: o que migra e o que não | 20% |
| M6 | 39 | custo, SLA e plano de contingência | 15% |
| M7 | 40 | apresentação do dossiê | 5% |

---

## 📚 Índice das listas

| Bloco | Aulas | Tema |
|---|---|---|
| **1** | [01](exercicios/aula01) · 02 · 03 · 04 · 05 | evolução, classificação, OSI, TCP/IP, enlace |
| **2** | 06 · 07 · 08 · 09 · 10 | IPv4, VLSM, IPv6, ARP e ICMP, NAT e DHCP |
| **3** | 11 · 12 · 13 · 14 · 15 | TCP, UDP e QUIC, DNS, HTTP e TLS, Wireshark |
| **4** | 16 · 17 · 18 · 19 · 20 | VLAN, rotas, algoritmos, OSPF, BGP |
| **5** | 21 · 22 · 23 · 24 · 25 | administração, segurança, VPN, monitoração, diagnóstico |
| **6** | 26 · 27 · 28 · 29 · 30 | nuvem, virtualização, contêineres, elasticidade, resiliência |
| **7** | 31 · 32 · 33 · 34 · 35 | IaaS, PaaS, SaaS, modelos de entrega, VPC |
| **8** | 36 · 37 · 38 · 39 · 40 | custo, SLA, riscos, contingência, apresentação |

As listas são publicadas **na semana da aula correspondente**.

---

## 🧰 Ferramentas

| Ferramenta | Onde obter |
|---|---|
| Wireshark | <https://www.wireshark.org/download.html> |
| Cisco Packet Tracer | <https://www.netacad.com/courses/packet-tracer> (conta gratuita) |
| GNS3 | <https://www.gns3.com/software/download> |
| Docker | <https://docs.docker.com/get-docker/> |
| draw.io | <https://app.diagrams.net> |

⚠️ **Laboratório de nuvem:** use a camada gratuita e **desligue o que criar**. A
última etapa de todo roteiro é a desmontagem. Recurso esquecido ligado gera cobrança
na sua conta.

---

## 📖 Bibliografia

**Básica:** COMER, D. E. *Interligação em redes com TCP/IP*, 6. ed. · *Cloud
computing* (SAGAH, 2020) · MORAIS et al., *Introdução a Big Data e IoT*.

**Complementar:** KUROSE, J. F. *Redes de computadores e a internet* ·
TANENBAUM, A. S. *Redes de computadores*, 5. ed. · STALLINGS, W. *Redes e sistemas
de comunicação de dados* · FOROUZAN, B. A. *Comunicação de dados e redes* ·
SOUSA, L. B. *TCP/IP e conectividade em redes*.

---

## 🤝 Colaboração e integridade

✅ **Permitido:** discutir ideias com colegas; consultar documentação, RFC e
tutoriais; usar assistentes de IA **desde que** você declare o uso no `RESPOSTAS.md`
e **entenda** cada linha entregue.

❌ **Não permitido:** copiar resposta de outro aluno; entregar saída de comando que
você não executou; inventar número; commitar segredo.

> **Posso pedir que você explique qualquer parte da sua entrega.** Não conseguir
> explicar zera o item — independentemente de onde a resposta veio.

Saída de comando fabricada é o caso mais grave, porque a disciplina inteira depende
de medição. Zera a entrega.

---

**Dúvidas?** Abra uma [Issue](../../issues) ou pergunte em sala.
