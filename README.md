# 🌐 Topologias e Roteamento de Redes — Cisco Packet Tracer

Projeto prático de infraestrutura e arquitetura de redes desenvolvido no **Cisco Packet Tracer**, consolidando os conceitos de conectividade local, segmentação de sub-redes, roteamento e serviços de rede aplicados na criação de uma intranet corporativa.

---

## 🎯 Objetivo do Projeto

Simular o funcionamento de uma rede local (LAN) e sua interconexão entre diferentes segmentos de rede (estações de Manufatura, Acabamento, Embalagem e infraestrutura de Servidores Fábrica/DNS), aplicando boas práticas de endereçamento IP, segurança na camada de enlace e monitoramento de tráfego ponta a ponta.

### 🗺️ Arquitetura Lógica da Topologia

![Topologia da Intranet no Cisco Packet Tracer](topologia-intranet.png)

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
