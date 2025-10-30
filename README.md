# Documentação Técnica – Placa de Automação BRTRONIC-ESP32-ETH-2R-5IN-V1  
**Versão 1.0** – *30 de Outubro de 2025*  
**Produto:** Placa de Controle IoT com Ethernet, 2 Relés e 5 Entradas Protegidas  

---

## Sumário
1. [Visão Geral](#visão-geral)  
2. [Especificações Técnicas](#especificações-técnicas)  
3. [Recursos e Benefícios](#recursos-e-benefícios)  
4. [Diagrama de Blocos](#diagrama-de-blocos)  
5. [Descrição dos Componentes](#descrição-dos-componentes)  
6. [Conexões e Pinagem](#conexões-e-pinagem)  
7. [Aplicações Práticas](#aplicações-práticas)  
8. [Programação e Firmware](#programação-e-firmware)  
9. [Segurança e Proteção](#segurança-e-proteção)  
10. [Dados para Fabricação](#dados-para-fabricação)  
11. [Contato e Suporte](#contato-e-suporte)  

---

## Visão Geral

A **Placa ESP32-ETH-2R-5IN** é um módulo de automação IoT robusto, projetado para **aplicações residenciais, comerciais e industriais**. Combina a potência do microcontrolador **ESP32-WROOM-32**, conectividade **Ethernet 10/100 Mbps** via chip **W5500**, **dois relés de 10A**, e **cinco entradas digitais com proteção contra surtos até 220V**.

Com entrada de alimentação **AC 100–220V** (convertida para DC 5V), **porta USB para programação**, e design compacto (120.63 x 82 mm), é ideal para controle remoto, automação predial, monitoramento e integração com sistemas SCADA, Home Assistant, Node-RED ou MQTT.

---

## Especificações Técnicas

| Item | Especificação |
|------|---------------|
| **Microcontrolador** | ESP32-WROOM-32 (Dual-core, 240 MHz, Wi-Fi + Bluetooth) |
| **Memória** | 520 KB SRAM, 4 MB Flash |
| **Ethernet** | W5500 – **10/100 Mbps** (Full/Half Duplex) |
| **Relés** | 2x SPDT, 10A/250VAC, 10A/30VDC |
| **Entradas Digitais** | 5x com proteção lógica (Zener + resistores) |
| **Alimentação** | AC 100–220V → DC 5V/2A (fonte integrada) |
| **Programação** | USB-Serial (CP2102 ou CH340), compatível com Arduino IDE, ESP-IDF |
| **Dimensões** | 120.63 mm × 82 mm |
| **Temperatura de Operação** | -20°C a +70°C |
| **Certificação** | Projeto compatível com CE (EMC, LVD) |
| **Montagem** | 4 furos Ø3.2 mm para fixação em caixa DIN ou painel |

---

## Recursos e Benefícios

| Recurso | Benefício |
|-------|---------|
| **Ethernet 10/100 Mbps (W5500)** | Conexão estável, ideal para redes industriais, sem interferência Wi-Fi |
| **2 Relés 10A** | Acionamento direto de cargas: luzes, motores, bombas, válvulas |
| **5 Entradas Protegidas** | Leitura segura de sensores, botões, fim de curso — **suporta erro de conexão até 220V** |
| **Fonte AC/DC Integrada** | Não precisa de fonte externa — plug and play em 110V/220V |
| **USB para Programação** | Atualização de firmware sem ferramentas especiais |
| **Proteção Completa** | Zener 3.3V + 10kΩ + 330Ω por entrada → **imune a curto, surto, inversão** |
| **Plano de GND Sólido** | Baixo ruído, alta imunidade eletromagnética |
| **Design Industrial** | Furos de fixação, bornes parafuso, silkscreen clara |

> **W5500 = 10/100 Mbps** (não 1000 Mbps) – suficiente para 99% das aplicações IoT.

---

## Diagrama de Blocos

```mermaid
graph TD
    A[AC 100-220V] --> B[Fonte 5V/2A]
    B --> C[ESP32-WROOM-32]
    B --> D[W5500 Ethernet]
    B --> E[Relé K1]
    B --> F[Relé K2]
    C -->|SPI| D
    C -->|GPIO25| E
    C -->|GPIO26| F
    G[IN1 a IN5] -->|Protegidas| C
    H[USB] --> C
    I[RJ45] --> D
