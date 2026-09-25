# Lab-01-Wireshark
Laboratorio de análise de trafego de rede utilizando wireshark, com estudos de DNS, TCP, UDP, ARP

# 🔐 Lab 01 — Análise de Tráfego de Rede com Wireshark

## 🎯 Objetivo

Analisar o tráfego de rede utilizando o Wireshark, identificando protocolos e compreendendo conceitos fundamentais de comunicação em redes.

## 🔎 Análise DNS

Durante a captura de tráfego, foi identificada uma consulta DNS para o domínio `accounts.google.com`.

A resposta DNS retornou o endereço IPv4 `64.233.186.84`, por meio de um registro do tipo `A`.

A análise permitiu observar na prática como o DNS realiza a resolução de um nome de domínio para um endereço IP.

### Evidência

![Consulta DNS](evidencias/dns.png)



## 🔗 Análise TCP — Three-Way Handshake

Durante a análise do tráfego TCP, foi identificado o processo de estabelecimento de uma conexão utilizando o Three-Way Handshake.

A comunicação analisada ocorreu entre o endereço `192.168.15.8` e o endereço `162.159.135.234`, utilizando a porta `443` no servidor e a porta `22177` no cliente.

O processo foi identificado em três etapas:

1. **SYN** — pacote 2608: `192.168.15.8:22177 → 162.159.135.234:443`
2. **SYN/ACK** — pacote 3130: `162.159.135.234:443 → 192.168.15.8:22177`
3. **ACK** — pacote 3157: `192.168.15.8:22177 → 162.159.135.234:443`

Essa sequência demonstra o estabelecimento da conexão TCP entre o cliente e o servidor.

### Evidência

![TCP Three-Way Handshake](evidencias/tcp-handshake.png)


## 🔎 Análise ARP

Durante a captura, foi identificado tráfego ARP utilizado para realizar a resolução de endereços na rede local.

O ARP permite descobrir o endereço MAC associado a um determinado endereço IP, possibilitando a comunicação entre dispositivos dentro da rede local.

Na captura, foi identificada uma mensagem ARP do tipo **Request**, utilizada para solicitar a identificação do dispositivo associado ao endereço IP analisado.

### Evidência

![Tráfego ARP](evidencias/arp.png)


## 🔗 Análise UDP

Durante a captura de tráfego, foi identificado um pacote utilizando o protocolo UDP.

O pacote analisado utilizou a porta de origem `443` e a porta de destino `58316`.

Diferentemente do TCP, o UDP não estabelece uma conexão por meio de um Three-Way Handshake. Ele realiza o envio de datagramas sem estabelecer previamente uma conexão.

### Evidência

![Tráfego UDP](evidencias/udp.png)
