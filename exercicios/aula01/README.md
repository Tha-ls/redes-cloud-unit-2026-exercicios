# Exercício — Aula 01: Evolução das Redes e Comutação

**Disciplina:** Redes e Cloud Computing (`F105414`) — UNIT 2026
**Entrega:** até a véspera da Aula 02, 23h59 — PR `[Aula 01] Seu Nome Completo`

> ⚠️ **Saída de comando é copiada, não descrita.** "Deu 12 saltos" não vale ponto; o
> bloco com a saída completa vale.

---

## Parte A — Linha do tempo comentada (25 pontos)

Escolha **seis** dos saltos abaixo e, para cada um, escreva o que ele resolveu e o
que ele criou.

```
comutacao de pacotes (1960s)  ·  ARPANET (1969)  ·  Ethernet (1973)
TCP/IP proposto (1974)  ·  TCP/IP na ARPANET (1983)  ·  DNS (1983)
Web (1991)  ·  CIDR (1993)  ·  NAT (1994)  ·  IPv6 (1998)
banda larga e mobilidade (2000s)  ·  nuvem comercial (2006)
conteiner e orquestracao (2010s)
```

Formato de cada um:

```markdown
### DNS (1983)

**O problema que resolvia:** a correspondência entre nome e endereço era um arquivo
único, o `HOSTS.TXT`, distribuído por cópia. Com o crescimento da rede, o arquivo
parou de caber e parou de ficar atualizado.

**A solução:** hierarquia delegada — cada nível responde pelo que está abaixo dele,
e ninguém precisa conhecer a lista inteira.

**O que isso criou:** dependência de um serviço de resolução. Quando o DNS falha, a
rede está funcionando e nada funciona — porque o nome não vira endereço.
```

⚠️ **A terceira seção é a que vale a maior parte dos pontos.** Todo salto resolveu
um problema e criou outro; a lista quer o par completo. Resposta que só descreve a
tecnologia vale um terço.

Os seis escolhidos precisam incluir **ao menos um** dos três da escassez de IPv4
(CIDR, NAT, IPv6) e **ao menos um** dos dois últimos (nuvem, contêiner).

---

## Parte B — Circuitos × pacotes (25 pontos)

Para cada cenário, escolha o modelo de comutação adequado e defenda a escolha.

| # | Cenário | Pts |
|---|---|---|
| B1 | Cirurgia assistida à distância: o cirurgião está em Recife, o paciente em Petrolina, e o instrumento responde ao movimento da mão em tempo real | 6 |
| B2 | Backup noturno de 400 GB entre a matriz e um centro de distribuição, entre 23h e 05h | 6 |
| B3 | Os 40 vendedores da Conecta Agreste sincronizando pedidos ao longo do dia, cada um com poucos kilobytes por vez | 6 |
| B4 | Telefonia VoIP entre as quatro unidades, com 30 chamadas simultâneas no pico | 7 |

Cada resposta precisa ter:

```markdown
**Modelo escolhido:** 
**O que o cenário exige:** (previsibilidade? eficiência? resiliência? custo?)
**Por que o outro modelo é pior aqui:** 
**O que se perde com a escolha:** 
```

A última linha é a que separa as respostas. Nenhuma das duas opções é gratuita.

**B5 (opcional, sem pontos, mas comentada na correção).** O B4 é o cenário em que a
resposta "certa" mudou nos últimos vinte anos. VoIP roda sobre comutação de pacotes
hoje, e a telefonia tradicional era de circuitos. O que mudou para tornar isso
viável?

---

## Parte C — Laboratório: o caminho real (30 pontos)

**C1 (6 pts) — Onde você está.**

```bash
# Linux / macOS
ip addr ; ip route
# Windows
ipconfig /all ; route print
```

Cole a saída e responda: qual o seu endereço, qual a máscara, qual o gateway. Diga
também se o seu endereço é privado ou público, e como você sabe.

**C2 (8 pts) — Alcance e atraso.**

```bash
ping -c 20 1.1.1.1
ping -c 20 www.unit.br
ping -c 20 <um endereco fora do Brasil, por exemplo www.mit.edu>
```

Monte a tabela:

| Destino | Mínimo | Médio | Máximo | Perda | Variação (máx − mín) |
|---|---|---|---|---|---|

E responda: qual destino tem a **maior variação**? Por que a variação existe, se o
caminho é o mesmo?

**C3 (12 pts) — Quatro caminhos.**

```bash
traceroute www.unit.br
traceroute 1.1.1.1
traceroute www.mit.edu
traceroute <o site de uma empresa do Porto Digital, a sua escolha>
```

Cole as quatro saídas completas e responda:

1. Quantos saltos até cada destino?
2. Quantos saltos os quatro caminhos têm **em comum** no início? O que esse ponto de
   divergência representa?
3. Em qual salto o atraso **dá o maior pulo**? O que costuma haver ali?
4. Há linhas com `* * *`? O que elas significam — e o que elas **não** significam?
5. Algum nome de roteador intermediário revela cidade ou operadora? Cole a linha.
6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?

**C4 (4 pts) — Duas redes.**

Repita o `ping` para `www.unit.br` em duas redes diferentes (por exemplo, wi-fi e
dados móveis). Compare atraso, variação e perda, e explique a diferença com o que a
aula apresentou.

---

## Parte D — Primeira leitura da Conecta Agreste (20 pontos)

Leia a especificação do projeto em [`projeto/README.md`](../../projeto/README.md) e
classifique os cinco problemas relatados pelo cliente.

**D1 (12 pts).** Para cada problema, preencha:

| # | Problema | Natureza | Por quê |
|---|---|---|---|
| P1 | link da matriz cai e os centros param | | |
| P2 | rede sem fio falha no fundo do galpão | | |
| P3 | ninguém sabe qual IP é de quê | | |
| P4 | vendedor não sincroniza no interior | | |
| P5 | não há monitoração | | |

A coluna **natureza** recebe uma ou mais de quatro opções: `rede`, `nuvem`,
`software`, `processo`. Problema pode ter mais de uma natureza — e dizer quais, e em
que proporção, é parte da resposta.

⚠️ **Não é para resolver.** É para classificar. Um problema classificado errado agora
custa um marco inteiro depois: uma equipe que trata o P4 como problema de link
compra banda e o vendedor continua sem sincronizar, porque a causa está em como o
aplicativo lida com sinal instável.

**D2 (8 pts).** Escolha **o problema mais caro para a empresa** e justifique com o
que a especificação informa: quantas pessoas ele afeta, quanto tempo já custou,
o que ele impede de acontecer.

Depois responda: o problema mais caro é o mesmo que o **mais urgente**? Se não, qual
é a diferença entre os dois, e qual deles você resolveria primeiro?

---

## Entrega

```
exercicios/aula01/
└── RESPOSTAS.md          # Partes A, B, C e D, com as saidas coladas
```

---

## Rubrica

| Critério | Pontos |
|---|---|
| Corretude técnica | 35 |
| Justificativa das decisões e leituras | 30 |
| Completude das saídas de comando e das análises | 25 |
| Clareza e organização | 10 |

**Prazo:** véspera da Aula 02, 23h59. Atraso de até 7 dias: −20 pontos. Acima disso,
não é corrigido.

---

## 🎁 Bônus (+10 pontos)

Execute o `traceroute` para o **mesmo destino** em três momentos distintos do dia —
por exemplo 08h, 14h e 22h.

Compare as três saídas: o caminho mudou? O número de saltos mudou? O atraso mudou?

E responda: se o caminho mudou sem ninguém ter configurado nada, o que isso diz
sobre quem decide o caminho? Se **não** mudou, isso contradiz o que a aula apresentou
sobre comutação de pacotes?

*(As duas respostas podem estar corretas. O que se avalia é o argumento.)*
