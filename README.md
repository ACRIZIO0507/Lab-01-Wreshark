# Lab-01-Wireshark
Laboratorio de análise de trafego de rede utilizando wireshark, com estudos de DNS, TCP, UDP, ARP

# 🔐 Lab 01 — Análise de Tráfego de Rede com Wireshark

## 🎯 Objetivo

Analisar o tráfego de rede utilizando o Wireshark, identificando protocolos e compreendendo conceitos fundamentais de comunicação em redes.

## 🔎 Análise DNS

### O que é DNS?

O DNS (Domain Name System) é responsável por traduzir nomes de domínio, como `accounts.google.com`, em endereços IP que podem ser utilizados na comunicação entre dispositivos.

### O que foi observado?

Durante a captura de tráfego, foi identificada uma consulta DNS para o domínio `accounts.google.com`.

A resposta DNS retornou o endereço IPv4 `64.233.186.84`, por meio de um registro do tipo `A`.

A análise permitiu observar na prática como o DNS realiza a resolução de um nome de domínio para um endereço IP.

### Evidência

![Consulta DNS](evidencias/dns.png)



## 🔗 Análise TCP — Three-Way Handshake

### O que é TCP?

O TCP (Transmission Control Protocol) é um protocolo orientado à conexão. Antes da transmissão dos dados, cliente e servidor estabelecem uma conexão utilizando o Three-Way Handshake.

### O que foi observado?

Durante a análise do tráfego, foi identificada uma comunicação entre o endereço `192.168.15.8` e o endereço `162.159.135.234`, utilizando a porta `443` no servidor e a porta `22177` no cliente.

O estabelecimento da conexão ocorreu em três etapas:

**1. SYN**

`192.168.15.8:22177 → 162.159.135.234:443`

O cliente envia um pacote SYN para iniciar uma conexão com o servidor.

**2. SYN/ACK**

`162.159.135.234:443 → 192.168.15.8:22177`

O servidor responde com SYN/ACK, indicando que recebeu a solicitação e está preparado para estabelecer a conexão.

**3. ACK**

`192.168.15.8:22177 → 162.159.135.234:443`

O cliente envia o ACK, confirmando o recebimento da resposta do servidor.

Essa sequência demonstra o estabelecimento de uma conexão TCP entre o cliente e o servidor.

### Evidência

![Evidência do Three-Way Handshake](evidencias/tcp-handshake.png)


## 🔎 Análise ARP

### O que é ARP?

O ARP (Address Resolution Protocol) é utilizado em redes locais para descobrir qual endereço MAC está associado a determinado endereço IP.

### O que foi observado?

Durante a captura, foi identificado tráfego ARP utilizado para realizar a resolução de endereços na rede local.

O ARP permite descobrir o endereço MAC associado a um determinado endereço IP, possibilitando a comunicação entre dispositivos dentro da rede local.

Na captura, foi identificada uma mensagem ARP do tipo **Request**, utilizada para solicitar a identificação do dispositivo associado ao endereço IP analisado.

### Request e Reply

**ARP Request:** é uma solicitação enviada para descobrir qual dispositivo possui determinado endereço IP.

Exemplo observado:

`Who has 192.168.229.155? Tell 192.168.229.53`

**ARP Reply:** é a resposta enviada pelo dispositivo que possui o endereço IP solicitado, informando seu endereço MAC.

Exemplo observado:

`192.168.229.155 is at 30:f6:ef:5d:b9:70`


### Evidência

![Evidência da análise ARP](evidencias/arp.png)


## 🔗 Análise UDP

### O que é UDP?

O UDP (User Datagram Protocol) é um protocolo de transporte que permite o envio de datagramas sem estabelecer previamente uma conexão entre origem e destino.

Diferentemente do TCP, o UDP não utiliza o Three-Way Handshake para iniciar a comunicação.

### O que foi observado?

Durante a captura de tráfego, foi identificado um pacote utilizando o protocolo UDP.

O pacote analisado utilizou:

- **Porta de origem:** `443`
- **Porta de destino:** `58316`

Na captura, o Wireshark identificou o protocolo como **User Datagram Protocol**.

O pacote também apresentou **24 bytes de dados**.

### TCP × UDP

Uma diferença observada durante o laboratório é que o TCP estabelece uma conexão antes da comunicação, enquanto o UDP realiza o envio de datagramas sem estabelecer previamente uma conexão.

### Evidência

![Evidência da análise UDP](evidencias/udp.png)
