# RESPOSTAS — Aula 01

## Parte A — Linha do tempo comentada

## Parte A — Linha do tempo comentada

### Comutação de pacotes (1960s)

**O problema que resolvia:** as primeiras redes de comunicação eram baseadas principalmente em conexões dedicadas, nas quais um caminho precisava ser reservado para a comunicação. Isso poderia desperdiçar a capacidade da rede quando não houvesse dados sendo transmitidos e dificultava o compartilhamento eficiente dos recursos.

**A solução:** a comutação de pacotes dividiu as informações em pequenos blocos, chamados pacotes, que poderiam ser enviados pela rede e encaminhados de forma independente. Dessa maneira, vários dispositivos poderiam compartilhar os mesmos enlaces, utilizando a capacidade disponível de forma mais eficiente.

**O que isso criou:** a comunicação passou a depender do encaminhamento de vários pacotes pela rede, o que introduziu problemas como atrasos variáveis, perda de pacotes e necessidade de mecanismos para detectar erros e reorganizar os dados quando necessário.

### ARPANET (1969)

**O problema que resolvia:** havia a necessidade de conectar computadores localizados em diferentes instituições e permitir que eles compartilhassem informações e recursos. Uma rede precisava continuar funcionando mesmo quando algum enlace ou equipamento apresentasse problemas.

**A solução:** a ARPANET criou uma rede de computadores interligados por enlaces de comunicação e utilizou a comutação de pacotes para transportar os dados. A comunicação podia utilizar diferentes caminhos pela rede, em vez de depender de uma única conexão dedicada.

**O que isso criou:** a expansão de uma rede formada por diferentes computadores e instituições trouxe novos desafios de compatibilidade, gerenciamento e crescimento. Tornou-se necessário estabelecer padrões de comunicação que permitissem que diferentes redes e equipamentos se comunicassem de maneira consistente.

### TCP/IP na ARPANET (1983)

**O problema que resolvia:** diferentes redes e computadores precisavam de uma forma padronizada de comunicação. Sem protocolos comuns, conectar redes diferentes e fazer os dispositivos trocarem dados de maneira confiável seria muito mais difícil.

**A solução:** a adoção do conjunto de protocolos TCP/IP pela ARPANET estabeleceu uma forma padronizada de comunicação entre redes diferentes. O IP ficou responsável pelo endereçamento e encaminhamento dos pacotes, enquanto o TCP fornecia mecanismos para organizar a comunicação e controlar a entrega dos dados.

**O que isso criou:** a possibilidade de interligar diversas redes independentes aumentou muito a capacidade de expansão da Internet. Ao mesmo tempo, o crescimento de uma rede aberta e interconectada criou novos desafios de segurança, gerenciamento de endereços e controle do tráfego.

### DNS (1983)

**O problema que resolvia:** a correspondência entre nomes e endereços era mantida em um arquivo chamado `HOSTS.TXT`, que precisava ser distribuído e atualizado. Com o crescimento da rede, esse modelo ficou difícil de manter e a informação podia ficar desatualizada.

**A solução:** o DNS criou uma estrutura hierárquica e distribuída para a resolução de nomes. Em vez de uma única lista contendo todos os computadores, diferentes níveis da hierarquia poderiam responder pelos nomes sob sua responsabilidade.

**O que isso criou:** a comunicação passou a depender de um serviço de resolução de nomes. Quando o DNS apresenta uma falha, a conectividade IP pode continuar funcionando, mas os usuários podem não conseguir acessar serviços utilizando seus nomes.

### IPv6 (1998)

**O problema que resolvia:** o crescimento da Internet aumentou a quantidade de dispositivos conectados e tornou evidente a limitação do espaço de endereços do IPv4. Era necessário um espaço de endereçamento muito maior para permitir a expansão da rede.

**A solução:** o IPv6 foi desenvolvido com endereços de 128 bits, proporcionando um espaço de endereçamento muito maior do que o IPv4. Isso permite uma quantidade extremamente maior de endereços disponíveis para dispositivos e redes.

**O que isso criou:** a existência de IPv4 e IPv6 ao mesmo tempo criou um período de coexistência entre os dois protocolos. A transição exige mecanismos e configurações para permitir que equipamentos e redes IPv4 e IPv6 continuem funcionando durante a adoção do novo protocolo.

### Nuvem comercial (2006)

**O problema que resolvia:** empresas e usuários precisavam adquirir, instalar e manter servidores e outros recursos de infraestrutura mesmo quando a demanda variava. Isso exigia investimento inicial, espaço físico, manutenção e planejamento de capacidade.

**A solução:** a computação em nuvem comercial passou a oferecer recursos de computação, armazenamento e outros serviços de infraestrutura pela rede, permitindo que os usuários utilizassem esses recursos conforme a necessidade, sem precisar manter toda a infraestrutura fisicamente.

**O que isso criou:** a dependência de provedores e da conectividade de rede aumentou. Uma empresa pode deixar de controlar diretamente parte da infraestrutura que utiliza e ficar dependente da disponibilidade do provedor, da conexão e das condições do serviço contratado.

## Parte B — Circuitos × pacotes

### B1 — Cirurgia assistida à distância

**Modelo escolhido:** comutação de circuitos.

**O que o cenário exige:** o cenário exige principalmente previsibilidade e baixa variação no atraso, pois o instrumento precisa responder aos movimentos do cirurgião em tempo real. Uma variação imprevisível no tempo de resposta pode prejudicar a precisão da operação.

**Por que o outro modelo é pior aqui:** na comutação de pacotes, os recursos da rede são compartilhados e os pacotes podem enfrentar filas e variações de atraso. Também pode ocorrer perda de pacotes. Essas características são mais problemáticas em uma aplicação que depende de respostas previsíveis em tempo real.

**O que se perde com a escolha:** a capacidade reservada pode ficar subutilizada quando não há dados sendo transmitidos. Portanto, a comutação de circuitos oferece maior previsibilidade, mas pode utilizar a capacidade da rede de forma menos eficiente.

### B2 — Backup noturno de 400 GB

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** o cenário exige principalmente eficiência no uso da rede e capacidade de transferir os 400 GB dentro da janela de seis horas. Como o backup ocorre durante a noite e não precisa responder em tempo real, a previsibilidade imediata do atraso é menos importante.

**Por que o outro modelo é pior aqui:** a comutação de circuitos reservaria uma capacidade dedicada durante a comunicação. Como o backup possui uma janela de várias horas e não exige resposta em tempo real, essa reserva pode ser menos eficiente do que compartilhar os recursos da rede com outras comunicações.

**O que se perde com a escolha:** a comutação de pacotes não oferece a mesma previsibilidade de atraso de uma conexão dedicada. Os pacotes podem enfrentar filas e variações no tempo de entrega e podem precisar ser retransmitidos em caso de perda. Para um backup com uma janela de seis horas, essa perda de previsibilidade é aceitável.

### B3 — Sincronização dos vendedores

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** o cenário exige principalmente eficiência e compartilhamento dos recursos da rede. São 40 vendedores realizando pequenas sincronizações ao longo do dia, portanto não seria necessário reservar uma conexão exclusiva para cada comunicação.

**Por que o outro modelo é pior aqui:** a comutação de circuitos reservaria recursos para as comunicações, mesmo quando os vendedores não estivessem transmitindo dados. Como cada sincronização envolve poucos kilobytes e acontece de forma intermitente, essa reserva poderia desperdiçar capacidade da rede.

**O que se perde com a escolha:** a comunicação por pacotes pode apresentar variação no atraso e perda de pacotes, especialmente quando a rede estiver congestionada. Em compensação, a capacidade disponível pode ser compartilhada entre os vendedores de maneira mais eficiente.

### B4 — Telefonia VoIP

**Modelo escolhido:** comutação de pacotes.

**O que o cenário exige:** o cenário exige eficiência no compartilhamento da rede, pois existem quatro unidades e até 30 chamadas simultâneas no pico. Ao mesmo tempo, a comunicação de voz exige controle de atraso, variação de atraso e perda de pacotes para manter uma boa qualidade na chamada.

**Por que o outro modelo é pior aqui:** a comutação de circuitos reservaria um caminho e uma capacidade para cada chamada. Isso poderia garantir maior previsibilidade, mas seria menos eficiente para uma infraestrutura que precisa atender várias unidades e diferentes comunicações ao mesmo tempo.

**O que se perde com a escolha:** a comutação de pacotes não garante a mesma previsibilidade de uma conexão dedicada. Congestionamento pode causar atraso, variação no atraso e perda de pacotes, prejudicando a qualidade da voz. Por isso, uma rede VoIP precisa de capacidade suficiente e mecanismos para lidar com o tráfego de voz.

### B5 — Por que o VoIP passou a usar comutação de pacotes?

A telefonia tradicional utilizava comutação de circuitos porque precisava de uma comunicação com capacidade reservada e previsível para manter a qualidade da chamada. Com a evolução das redes de pacotes, elas passaram a oferecer maior capacidade, velocidades mais altas e mecanismos para lidar melhor com atraso, perda e congestionamento.

Além disso, a voz passou a ser digitalizada e transportada como dados, permitindo que as chamadas compartilhassem a mesma infraestrutura utilizada por outros serviços de rede. Dessa forma, o VoIP conseguiu utilizar a comutação de pacotes, aproveitando melhor a capacidade disponível e reduzindo a necessidade de circuitos dedicados para cada chamada.

A mudança não eliminou os problemas da comutação de pacotes: voz continua sendo sensível a atraso, variação de atraso e perda de pacotes. O que mudou foi a capacidade das redes e a existência de mecanismos para controlar esses efeitos, tornando a comunicação de voz por pacotes viável.

## Parte C — Laboratório: o caminho real

### C1 — Onde você está

**Saída do comando `ipconfig /all`:**

```Configuração de IP do Windows

   Nome do host. . . . . . . . . . . . . . . . : SULLBIS05ACD23N
   Sufixo DNS primário . . . . . . . . . . . . : acd.grupotiradentes.com
   Tipo de nó . . . . . . . . . . . . . . . .  : ponto a ponto
   Roteamento de IP ativado. . . . . . . . . . : não
   Proxy WINS ativado. . . . . . . . . . . . . : não
   Lista de pesquisa de sufixo DNS . . . . . . : acd.grupotiradentes.com

Adaptador Ethernet Ethernet:

   Sufixo DNS específico de conexão. . . . . . : 
   Descrição . . . . . . . . . . . . . . . . . : VirtualBox Host-Only Ethernet Adapter
   Endereço Físico . . . . . . . . . . . . . . : 0A-00-27-00-00-03
   DHCP Habilitado . . . . . . . . . . . . . . : Não
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 de link local . . . . . . . . : fe80::6931:cd76:1012:9e5a%3(Preferencial) 
   Endereço IPv4. . . . . . . .  . . . . . . . : 192.168.56.1(Preferencial) 
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.255.0
   Gateway Padrão. . . . . . . . . . . . . . . : 
   IAID de DHCPv6. . . . . . . . . . . . . . . : 571080743
   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-30-1E-7B-84-74-86-E2-F7-56-8A
   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado

Adaptador Ethernet Ethernet 2:

   Sufixo DNS específico de conexão. . . . . . : acd.grupotiradentes.com
   Descrição . . . . . . . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   Endereço Físico . . . . . . . . . . . . . . : 74-86-E2-F7-56-8A
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim
   Endereço IPv6 de link local . . . . . . . . : fe80::b116:f50:8316:39b2%13(Preferencial) 
   Endereço IPv4. . . . . . . .  . . . . . . . : 10.63.6.33(Preferencial) 
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.254.0
   Concessão Obtida. . . . . . . . . . . . . . : quarta-feira, 26 de agosto de 2026 18:06:04
   Concessão Expira. . . . . . . . . . . . . . : quinta-feira, 27 de agosto de 2026 02:06:04
   Gateway Padrão. . . . . . . . . . . . . . . : 10.63.7.254
   Servidor DHCP . . . . . . . . . . . . . . . : 10.255.221.22
   IAID de DHCPv6. . . . . . . . . . . . . . . : 259294946
   DUID de Cliente DHCPv6. . . . . . . . . . . : 00-01-00-01-30-1E-7B-84-74-86-E2-F7-56-8A
   Servidores DNS. . . . . . . . . . . . . . . : 172.24.45.6
                                                 172.24.46.6
   NetBIOS em Tcpip. . . . . . . . . . . . . . : Habilitado

Adaptador de Rede sem Fio Wi-Fi:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . : acd.grupotiradentes.com
   Descrição . . . . . . . . . . . . . . . . . : Intel(R) Wi-Fi 6E AX210 160MHz
   Endereço Físico . . . . . . . . . . . . . . : A4-F9-33-A7-D9-06
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Conexão Local* 9:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . : 
   Descrição . . . . . . . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter
   Endereço Físico . . . . . . . . . . . . . . : A4-F9-33-A7-D9-07
   DHCP Habilitado . . . . . . . . . . . . . . : Sim
   Configuração Automática Habilitada. . . . . : Sim

Adaptador de Rede sem Fio Conexão Local* 10:

   Estado da mídia. . . . . . . . . . . . . .  : mídia desconectada
   Sufixo DNS específico de conexão. . . . . . : 
   Descrição . . . . . . . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter #2
   Endereço Físico . . . . . . . . . . . . . . : A6-F9-33-A7-D9-06
   DHCP Habilitado . . . . . . . . . . . . . . : Não
   Configuração Automática Habilitada. . . . . : Sim
PS C:\Users\14916012488\Documents\Redes-e-Cloud>
```

**Saída do comando `route print`:**

```===========================================================================
Lista de interfaces
  3...0a 00 27 00 00 03 ......VirtualBox Host-Only Ethernet Adapter
 13...74 86 e2 f7 56 8a ......Realtek PCIe GbE Family Controller
 12...a4 f9 33 a7 d9 06 ......Intel(R) Wi-Fi 6E AX210 160MHz
 18...a4 f9 33 a7 d9 07 ......Microsoft Wi-Fi Direct Virtual Adapter
 16...a6 f9 33 a7 d9 06 ......Microsoft Wi-Fi Direct Virtual Adapter #2
  1...........................Software Loopback Interface 1
===========================================================================

Tabela de rotas IPv4
===========================================================================
Rotas ativas:
Endereço de rede          Máscara   Ender. gateway       Interface   Custo
          0.0.0.0          0.0.0.0      10.63.7.254       10.63.6.33     25
        10.63.6.0    255.255.254.0      No vínculo        10.63.6.33    281
       10.63.6.33  255.255.255.255      No vínculo        10.63.6.33    281
      10.63.7.255  255.255.255.255      No vínculo        10.63.6.33    281
        127.0.0.0        255.0.0.0      No vínculo         127.0.0.1    331
        127.0.0.1  255.255.255.255      No vínculo         127.0.0.1    331
  127.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
     192.168.56.0    255.255.255.0      No vínculo      192.168.56.1    281
     192.168.56.1  255.255.255.255      No vínculo      192.168.56.1    281
   192.168.56.255  255.255.255.255      No vínculo      192.168.56.1    281
        224.0.0.0        240.0.0.0      No vínculo         127.0.0.1    331
        224.0.0.0        240.0.0.0      No vínculo      192.168.56.1    281
        224.0.0.0        240.0.0.0      No vínculo        10.63.6.33    281
  255.255.255.255  255.255.255.255      No vínculo         127.0.0.1    331
  255.255.255.255  255.255.255.255      No vínculo      192.168.56.1    281
  255.255.255.255  255.255.255.255      No vínculo        10.63.6.33    281
===========================================================================
Rotas persistentes:
  Nenhuma

Tabela de rotas IPv6
===========================================================================
Rotas ativas:
 Se destino de rede de métrica      Gateway
  1    331 ::1/128                  No vínculo
  3    281 fe80::/64                No vínculo
 13    281 fe80::/64                No vínculo
  3    281 fe80::6931:cd76:1012:9e5a/128
                                    No vínculo
 13    281 fe80::b116:f50:8316:39b2/128
                                    No vínculo
  1    331 ff00::/8                 No vínculo
  3    281 ff00::/8                 No vínculo
 13    281 ff00::/8                 No vínculo
===========================================================================
Rotas persistentes:
  Nenhuma
PS C:\Users\14916012488\Documents\Redes-e-Cloud> 
```

**Análise:**

O endereço IPv4 utilizado pela interface de rede conectada é `10.63.6.33`. A máscara de sub-rede é `255.255.254.0` e o gateway padrão é `10.63.7.254`.

O endereço `10.63.6.33` é privado porque pertence ao intervalo `10.0.0.0/8`, reservado para endereçamento de redes privadas. Portanto, esse endereço não é um endereço público da Internet.

A saída do `route print` confirma que o gateway padrão utilizado para destinos externos é `10.63.7.254`, através da interface `10.63.6.33`. A rota padrão aparece como `0.0.0.0` com máscara `0.0.0.0`, indicando que destinos que não possuem uma rota mais específica são encaminhados para esse gateway.

### C2 — Alcance e atraso

**Saídas dos comandos:**

```ping -n 20 1.1.1.1

Disparando 1.1.1.1 com 32 bytes de dados:
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=39ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=41ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=39ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=39ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=41ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=39ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=41ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=39ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=39ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=39ms TTL=53
Resposta de 1.1.1.1: bytes=32 tempo=40ms TTL=53

Estatísticas do Ping para 1.1.1.1:
    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de
             perda),
Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 39ms, Máximo = 41ms, Média = 39ms
PS C:\Users\14916012488\Documents\Redes-e-Cloud>
```

```ping -n 20 www.unit.br

Disparando group24.sites.hscoscdn20.net [199.60.103.2] com 32 bytes de dados:
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=43ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Esgotado o tempo limite do pedido.
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=41ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=41ms TTL=53
Esgotado o tempo limite do pedido.
Resposta de 199.60.103.2: bytes=32 tempo=41ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53

Estatísticas do Ping para 199.60.103.2:
    Pacotes: Enviados = 20, Recebidos = 18, Perdidos = 2 (10% de
             perda),
Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 39ms, Máximo = 43ms, Média = 40ms
PS C:\Users\14916012488\Documents\Redes-e-Cloud>
```

```ping -n 20 www.mit.edu

Disparando e9566.dscb.akamaiedge.net [23.214.225.151] com 32 bytes de dados:
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=161ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=159ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=158ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=159ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=159ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=159ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=158ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=161ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=160ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=161ms TTL=45
Resposta de 23.214.225.151: bytes=32 tempo=326ms TTL=45

Estatísticas do Ping para 23.214.225.151:
    Pacotes: Enviados = 20, Recebidos = 20, Perdidos = 0 (0% de
             perda),
Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 158ms, Máximo = 326ms, Média = 168ms
PS C:\Users\14916012488\Documents\Redes-e-Cloud> 
```

**Tabela dos resultados:**

| Destino       | Mínimo |  Médio | Máximo | Perda | Variação (máx − mín) |
| ------------- | -----: | -----: | -----: | ----: | -------------------: |
| `1.1.1.1`     |  39 ms |  39 ms |  41 ms |    0% |                 2 ms |
| `www.unit.br` |  39 ms |  40 ms |  43 ms |   10% |                 4 ms |
| `www.mit.edu` | 158 ms | 168 ms | 326 ms |    0% |               168 ms |

**Análise:**

O destino que apresentou a maior variação foi o `www.mit.edu`, com uma variação de 168 ms, calculada pela diferença entre o máximo de 326 ms e o mínimo de 158 ms.

A variação existe porque o tempo de resposta da rede pode mudar mesmo quando o caminho utilizado permanece o mesmo. Os pacotes podem encontrar diferentes níveis de congestionamento e filas nos equipamentos intermediários. No caso do MIT, quase todas as respostas ficaram próximas de 158 a 161 ms, mas uma resposta chegou a 326 ms, aumentando bastante a variação.

O `www.unit.br` apresentou 10% de perda, pois 2 dos 20 pacotes enviados não receberam resposta. Apesar disso, os pacotes que responderam apresentaram tempos entre 39 e 43 ms.

### C3 — Quatro caminhos

#### 1. `tracert www.unit.br`

```text
Rastreando a rota para group24.sites.hscoscdn20.net [199.60.103.2]
com no máximo 30 saltos:

  1    85 ms     2 ms     1 ms  10.63.7.254 
  2    <1 ms    <1 ms    <1 ms  10.255.221.22 
  3     *        *        *     Esgotado o tempo limite do pedido.
  4     2 ms     2 ms     3 ms  100.110.251.82 
  5    39 ms    39 ms    40 ms  100.126.6.86 
  6    40 ms    40 ms    39 ms  100.127.10.138 
  7    42 ms    42 ms    39 ms  100.126.6.73 
  8    39 ms    39 ms    40 ms  100.127.7.66 
  9    40 ms    40 ms    40 ms  100.126.6.29 
 10    41 ms    40 ms    40 ms  100.127.11.238 
 11    40 ms    40 ms    40 ms  ae1673.0.edge8.gru1.as7195.net [200.25.56.12] 
 12    39 ms    39 ms    39 ms  ae0.0.edge7.gru1.as7195.net [200.25.51.246] 
 13     *        *       73 ms  200.25.56.59 
 14    44 ms    43 ms    51 ms  172.68.16.93 
 15    40 ms    39 ms    40 ms  199.60.103.2 

Rastreamento concluído.

Rastreando a rota para one.one.one.one [1.1.1.1]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  10.63.7.254 
  2    <1 ms     1 ms     2 ms  10.255.221.22 
  3     *        *        *     Esgotado o tempo limite do pedido.
  4     2 ms     1 ms     2 ms  100.110.251.82 
  5    39 ms    37 ms    38 ms  100.126.6.86 
  6    41 ms    39 ms    40 ms  100.127.10.138 
  7    40 ms    40 ms    41 ms  100.126.6.73 
  8    37 ms    37 ms    38 ms  100.127.7.66 
  9    40 ms    40 ms    40 ms  100.126.6.29 
 10    40 ms    39 ms    40 ms  100.127.11.238 
 11    40 ms    48 ms    39 ms  ae1673.0.edge8.gru1.as7195.net [200.25.56.12] 
 12    41 ms    40 ms    40 ms  ae0.0.edge7.gru1.as7195.net [200.25.51.246] 
 13     *       44 ms     *     200.25.56.59 
 14    44 ms    48 ms    43 ms  172.68.16.33 
 15    40 ms    40 ms    40 ms  one.one.one.one [1.1.1.1] 

Rastreamento concluído.

Rastreando a rota para e9566.dscb.akamaiedge.net [23.49.179.66]
com no máximo 30 saltos:

  1     1 ms     1 ms     1 ms  10.63.7.254 
  2    <1 ms    <1 ms    <1 ms  10.255.221.22 
  3     *        *        *     Esgotado o tempo limite do pedido.
  4     1 ms     1 ms     1 ms  100.110.251.82 
  5    38 ms    38 ms    38 ms  100.126.6.86 
  6    39 ms    45 ms    40 ms  100.127.10.138 
  7    41 ms    40 ms    41 ms  100.126.6.73 
  8    37 ms    37 ms    37 ms  100.127.7.66 
  9    39 ms    41 ms    41 ms  100.127.9.13 
 10    41 ms    40 ms    39 ms  195.22.219.110 
 11   150 ms   150 ms   149 ms  89.221.41.155 
 12   149 ms   150 ms   149 ms  89.221.41.247 
 13   147 ms   147 ms   148 ms  ae14.r22.mia01.mag.netarch.akamai.com [23.192.9.140] 
 14   147 ms   148 ms   146 ms  ae1.r22.mia01.icn.netarch.akamai.com [23.192.9.75] 
 15   165 ms   173 ms   164 ms  ae4.r23.iad02.icn.netarch.akamai.com [23.32.62.106] 
 16   165 ms   165 ms   164 ms  ae0.r22.iad04.mag.netarch.akamai.com [23.209.165.140] 
 17   165 ms   164 ms   164 ms  ae2.r21.iad04.ien.netarch.akamai.com [23.209.170.77] 
 18   164 ms   164 ms   166 ms  ae23.r03.border101.iad02.fab.netarch.akamai.com [23.203.153.17] 
 19     *        *        *     Esgotado o tempo limite do pedido.
 20     *        *        *     Esgotado o tempo limite do pedido.
 21     *        *        *     Esgotado o tempo limite do pedido.
 22   164 ms   164 ms   164 ms  a23-49-179-66.deploy.static.akamaitechnologies.com [23.49.179.66] 

Rastreamento concluído.

Rastreando a rota para pitang.com [31.43.160.6]
com no máximo 30 saltos:

  1     2 ms     1 ms     1 ms  10.63.7.254 
  2    <1 ms    <1 ms    <1 ms  10.255.221.22 
  3     *        *        *     Esgotado o tempo limite do pedido.
  4     1 ms     2 ms     1 ms  100.110.251.82 
  5    38 ms    37 ms    38 ms  100.126.6.86 
  6    48 ms    58 ms    49 ms  100.127.10.134 
  7    14 ms    14 ms    16 ms  100.127.5.249 
  8     *        *        *     Esgotado o tempo limite do pedido.
  9     *        *        *     Esgotado o tempo limite do pedido.
 10     *        *        *     Esgotado o tempo limite do pedido.
 11    13 ms    14 ms    13 ms  sites.framer.app [31.43.160.6] 

Rastreamento concluído.

1. Quantos saltos até cada destino?

www.unit.br: 15 saltos.
1.1.1.1: 15 saltos.
www.mit.edu: 22 saltos.
pitang.com: 11 saltos.

2. Quantos saltos os quatro caminhos têm em comum no início? O que esse ponto de divergência representa?

Os quatro caminhos possuem os mesmos cinco primeiros saltos observáveis:

10.63.7.254 → 10.255.221.22 → * * * → 100.110.251.82 → 100.126.6.86

A partir daí, os caminhos começam a apresentar diferenças. Esse ponto de divergência representa a saída do trecho da rede que é comum aos destinos e o encaminhamento dos pacotes por diferentes rotas para chegar a cada destino.

3. Em qual salto o atraso dá o maior pulo? O que costuma haver ali?

O maior aumento de atraso aparece no caminho para o www.mit.edu, entre os saltos 10 e 11. O atraso passa de aproximadamente 40 ms para aproximadamente 150 ms.

Esse aumento é compatível com um trecho de longa distância. Nos saltos seguintes aparecem identificadores como mia01 e iad02, que indicam regiões associadas a Miami e Washington/Dulles. Esse trecho internacional explica parte do aumento significativo do atraso.

4. Há linhas com * * *? O que elas significam — e o que elas não significam?

Sim. Existem linhas com * * * nos quatro caminhos. Elas indicam que o equipamento correspondente não respondeu às mensagens do tracert dentro do tempo esperado.

Isso não significa necessariamente que o caminho esteja quebrado ou que os pacotes não estejam passando por aquele ponto. Nos próprios testes é possível observar que, mesmo depois de linhas com * * *, outros saltos continuam respondendo e o destino é alcançado.

5. Algum nome de roteador intermediário revela cidade ou operadora? Cole a linha.

Sim. No caminho para o www.mit.edu, aparecem nomes que revelam possíveis localidades:

ae14.r22.mia01.mag.netarch.akamai.com [23.192.9.140]

e:

ae4.r23.iad02.icn.netarch.akamai.com [23.32.62.106]

Os identificadores mia01 e iad02 são pistas sobre as regiões de Miami e Washington/Dulles.

6. O caminho até o MIT passa por onde? Ele é geograficamente o mais curto?

O caminho observado até o www.mit.edu passa inicialmente pelo trecho de rede comum aos demais destinos e depois segue por uma rota internacional. Os nomes dos roteadores mostram pontos associados a Miami e Washington/Dulles, antes de continuar pela infraestrutura da Akamai até o destino.

Esse não precisa ser o caminho geograficamente mais curto. O roteamento da Internet não escolhe necessariamente a rota de menor distância física. A escolha do caminho depende da topologia da rede e das políticas de roteamento das redes envolvidas.

### C4 — Duas redes

Foram realizados testes para comparar duas conexões de rede diferentes. O primeiro teste foi realizado no computador conectado à rede do laboratório da faculdade. O segundo foi realizado no celular conectado à Internet residencial.

#### Teste 1 — Rede do laboratório

Comando utilizado:

```powershell
ping -n 20 www.unit.br

Resultado:

Mínimo: 39 ms
Médio: 40 ms
Máximo: 43 ms
Perda: 10%
Variação: 4 ms

Saída do teste:

Disparando group24.sites.hscoscdn20.net [199.60.103.2] com 32 bytes de dados:
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=43ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=39ms TTL=53
Esgotado o tempo limite do pedido.
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=41ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=41ms TTL=53
Esgotado o tempo limite do pedido.
Resposta de 199.60.103.2: bytes=32 tempo=41ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53
Resposta de 199.60.103.2: bytes=32 tempo=40ms TTL=53

Estatísticas do Ping para 199.60.103.2:
    Pacotes: Enviados = 20, Recebidos = 18, Perdidos = 2 (10% de
             perda),
Aproximar um número redondo de vezes em milissegundos:
    Mínimo = 39ms, Máximo = 43ms, Média = 40ms

    Teste 2 — Internet residencial

Comando utilizado:
ping -c 20 www.unit.br

Resultado:

Mínimo: 4,434 ms
Médio: 24,572 ms
Máximo: 106,875 ms
Perda: 0%
Variação: 102,441 ms

A variação foi calculada pela diferença entre o maior e o menor atraso:
106,875 ms - 4,434 ms = 102,441 ms

Saída do teste:

PING group24.sites.hscoscdn20.net (199.60.103.254) 56(84) bytes of data.
64 bytes from 199.60.103.254: icmp_seq=1 ttl=59 time=5.28 ms
64 bytes from 199.60.103.254: icmp_seq=2 ttl=59 time=26.3 ms
64 bytes from 199.60.103.254: icmp_seq=3 ttl=59 time=53.6 ms
64 bytes from 199.60.103.254: icmp_seq=4 ttl=59 time=7.61 ms
64 bytes from 199.60.103.254: icmp_seq=5 ttl=59 time=5.33 ms
64 bytes from 199.60.103.254: icmp_seq=6 ttl=59 time=4.70 ms
64 bytes from 199.60.103.254: icmp_seq=7 ttl=59 time=53.6 ms
64 bytes from 199.60.103.254: icmp_seq=8 ttl=59 time=5.93 ms
64 bytes from 199.60.103.254: icmp_seq=9 ttl=59 time=15.8 ms
64 bytes from 199.60.103.254: icmp_seq=10 ttl=59 time=28.1 ms
64 bytes from 199.60.103.254: icmp_seq=11 ttl=59 time=52.5 ms
64 bytes from 199.60.103.254: icmp_seq=12 ttl=59 time=5.01 ms
64 bytes from 199.60.103.254: icmp_seq=13 ttl=59 time=10.0 ms
64 bytes from 199.60.103.254: icmp_seq=14 ttl=59 time=28.6 ms
64 bytes from 199.60.103.254: icmp_seq=15 ttl=59 time=55.0 ms
64 bytes from 199.60.103.254: icmp_seq=16 ttl=59 time=4.94 ms
64 bytes from 199.60.103.254: icmp_seq=17 ttl=59 time=106 ms
64 bytes from 199.60.103.254: icmp_seq=18 ttl=59 time=12.9 ms
64 bytes from 199.60.103.254: icmp_seq=19 ttl=59 time=4.43 ms
64 bytes from 199.60.103.254: icmp_seq=20 ttl=59 time=6.64 ms

--- group24.sites.hscoscdn20.net ping statistics ---
20 packets transmitted, 20 received, 0% packet loss, time 19029ms
rtt min/avg/max/mdev = 4.434/24.572/106.875/26.428 ms

Comparação

Os resultados foram diferentes entre as duas conexões. Na rede do laboratório, o atraso ficou entre 39 ms e 43 ms, com média de 40 ms e variação de apenas 4 ms. Entretanto, houve 10% de perda dos pacotes.

Na Internet residencial, todos os 20 pacotes foram recebidos, resultando em 0% de perda. Porém, o atraso apresentou uma variação muito maior, passando de 4,434 ms para 106,875 ms, com média de 24,572 ms e variação de 102,441 ms.

Isso mostra que as características da rede podem influenciar tanto o atraso quanto a perda de pacotes. A rede do laboratório apresentou menor variação no atraso, mas teve perda de pacotes. Já a Internet residencial não apresentou perda, mas teve maior variação no tempo de resposta.

Como os testes foram realizados em dispositivos diferentes, essa comparação deve ser considerada uma comparação entre as duas conexões, e não um experimento controlado no mesmo computador.

## Parte D — Primeira leitura da Conecta Agreste

### D1 — Classificação dos problemas

| # | Problema | Natureza | Por quê |
|---|---|---|---|
| P1 | Link da matriz cai e os centros param | rede, nuvem | O problema envolve a dependência de conectividade entre a matriz e os três centros, pois o ERP está hospedado fisicamente na matriz. Quando o link da matriz cai, os centros ficam sem acesso ao ERP e a operação de separação, emissão de nota fiscal e expedição é interrompida. Também possui relação com nuvem porque a especificação aponta a arquitetura em nuvem como parte da resposta ao problema de continuidade quando o link da matriz cair. |
| P2 | Rede sem fio falha no fundo do galpão | rede | O problema está relacionado à cobertura e ao funcionamento da rede sem fio nos centros de distribuição. Os coletores perdem conexão em determinadas áreas do galpão e a conferência precisa ser refeita. |
| P3 | Ninguém sabe qual IP é de quê | rede, processo | O problema envolve a organização e o endereçamento da rede, pois não existe documentação dos endereços IP e há sobreposição entre faixas de duas unidades, impedindo que elas se comuniquem. Também é um problema de processo porque não existe uma documentação ou organização adequada para o gerenciamento dos endereços. |
| P4 | Vendedor não sincroniza no interior | software, rede | O problema envolve a rede porque os vendedores dependem de conectividade móvel em campo. Porém, a própria especificação informa que o aplicativo espera uma rede estável e falha quando o sinal oscila, caracterizando também um problema de software. |
| P5 | Não há monitoração | processo, rede | O problema está relacionado ao processo de operação e acompanhamento da infraestrutura, pois a empresa só descobre uma falha quando alguém reclama. Também está relacionado à rede, já que as falhas de conectividade não são monitoradas e o tempo para descobrir o problema é maior que o tempo de reparo. |

### D2 — Problema mais caro e mais urgente

**Problema mais caro: P1 — link da matriz cai e os centros param**

O P1 é o problema que apresenta o maior impacto financeiro e operacional para a empresa. Quando o link da matriz cai, os três centros de distribuição também ficam parados, pois dependem do acesso ao ERP que está hospedado na matriz.

O problema já ocorreu quatro vezes no último ano, e a maior interrupção durou 6 horas. Durante esse período, a empresa fica impossibilitada de realizar atividades importantes como separação de pedidos, emissão de notas fiscais e expedição.

Além disso, o impacto não fica limitado aos funcionários da matriz. A Conecta Agreste possui 240 colaboradores distribuídos entre a matriz, os três centros de distribuição e os vendedores em campo. Portanto, uma falha no link da matriz pode interromper uma parte significativa da operação da empresa.

**O problema mais caro é o mesmo que o mais urgente?**

Não necessariamente. O problema mais caro é aquele que gera maior impacto financeiro e operacional acumulado, enquanto o problema mais urgente é aquele que precisa ser tratado primeiro devido ao risco ou à necessidade imediata de evitar uma interrupção grave.

Neste caso, o P1 também pode ser considerado o mais urgente, porque uma nova queda do link da matriz pode interromper simultaneamente as operações dos centros de distribuição. Além disso, o problema já aconteceu quatro vezes no último ano e uma das interrupções chegou a durar 6 horas.

Por isso, eu resolveria o **P1 primeiro**, pois ele possui grande impacto sobre a operação da empresa e pode provocar uma paralisação simultânea dos centros de distribuição.
