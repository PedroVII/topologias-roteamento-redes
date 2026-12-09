# 🌐 Topologias e Roteamento de Redes — Cisco Packet Tracer

Projeto prático de infraestrutura e arquitetura de redes desenvolvido no **Cisco Packet Tracer**, consolidando os conceitos de conectividade local, segmentação de sub-redes, roteamento e serviços de rede aplicados na criação de uma intranet corporativa.

---

## 🎯 Objetivo do Projeto

Simular o funcionamento de uma rede local (LAN) e sua interconexão entre diferentes segmentos de rede (estações de Manufatura, Acabamento, Embalagem e infraestrutura de Servidores Fábrica/DNS), aplicando boas práticas de endereçamento IP, segurança na camada de enlace e monitoramento de tráfego ponta a ponta.

### 🗺️ Arquitetura Lógica da Topologia

![Topologia da Intranet no Cisco Packet Tracer](topologia-intranet.png)

---

### 📋 Plano de Endereçamento IP e Dispositivos

A intranet está segmentada em duas sub-redes principais interligadas pelo **Router0 (Cisco 1841)**: a rede operacional das estações de trabalho (`193.168.3.0/24`) e a rede dos servidores internos (`9.0.0.0/8`).

| Dispositivo | Modelo / Tipo | Interface | Endereço IP / Máscara | Default Gateway | Servidor DNS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Router0** | Cisco 1841 | `FastEthernet0/0` (LAN) | `193.168.3.1/24` | — | — |
| **Router0** | Cisco 1841 | `FastEthernet0/1` (Servidores) | `9.9.9.1/8` | — | — |
| **Switch0** | Cisco 2950T-24 | `Fa0/1` a `Fa0/7` (Ativas) | Camada 2 (VLAN 1) | — | — |
| **Switch1** | Cisco 2950-24 | `Fa0/1` a `Fa0/3` (Ativas) | Camada 2 (VLAN 1) | — | — |
| **Servidor DNS** | Server-PT | `FastEthernet0` | `9.0.9.9/8` | `9.9.9.1` | — |
| **Servidor fabrica** | Server-PT | `FastEthernet0` | `9.0.255.255/8` | `9.9.9.1` | — |
| **Acabamento 2** | PC-PT | `FastEthernet0` | `193.168.3.2/24` | `193.168.3.1` | `9.0.9.9` |
| **PC2 Embalagem 1** | PC-PT | `FastEthernet0` | `193.168.3.3/24` | `193.168.3.1` | `9.0.9.9` |
| **PC1 Acabamento 1** | PC-PT | `FastEthernet0` | `193.168.3.4/24` | `193.168.3.1` | `9.0.9.9` |
| **PC5 Embalagem 2** | PC-PT | `FastEthernet0` | `193.168.3.5/24` | `193.168.3.1` | `9.0.9.9` |
| **Manufatura 1** | PC-PT | `FastEthernet0` | `193.168.3.6/24` | `193.168.3.1` | `9.0.9.9` |
| **PC0 Manufatura 2** | PC-PT | `FastEthernet0` | `193.168.3.7/24` | `193.168.3.1` | `9.0.9.9` |

---

## 🛠️ Conceitos e Tecnologias Aplicadas

* **Conectividade e Comutação (Camada 2):** Interligação de estações de trabalho por meio de *switches*, diferenciação de domínios de colisão/broadcast e prevenção contra vulnerabilidades básicas em comutadores.
* **Endereçamento IP e Máscaras de Rede (Camada 3):** Planejamento de endereços IPv4, definição de máscaras de sub-rede e verificação de pertencimento de dispositivos à mesma rede lógica.
* **Roteamento entre Redes:** Configuração de roteadores e *default gateways* para permitir a comunicação entre diferentes sub-redes dentro da intranet.
* **Serviços de Rede Local:** Implementação e integração de servidores locais (como DHCP/DNS/Web) para automação e disponibilização de recursos internos.
* **Análise de Protocolos e Diagnóstico:** Inspeção do tráfego de pacotes (modelo em camadas, TCP/IP) e validação de conectividade utilizando ferramentas de diagnóstico como `ping` e `traceroute`.

* ## 📂 Estrutura do Repositório

```text
├── projeto-aula.pkt          # Arquivo principal da topologia no Cisco Packet Tracer
├── topologia-intranet.png    # Captura de tela da arquitetura lógica da rede
└── README.md                 # Documentação da arquitetura e conceitos aplicados
