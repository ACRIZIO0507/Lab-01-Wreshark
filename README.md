# Lab-01-Wreshark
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
