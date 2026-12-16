
# 🌐 Laboratório de Redes: VLSM, OSPF e DHCP no Cisco Packet Tracer

Este repositório contém o projeto prático de uma topologia de rede corporativa interligando duas redes locais (LANs) através de um enlace ponto-a-ponto (WAN), aplicando divisão de sub-redes sem desperdício (**VLSM**), roteamento dinâmico (**OSPF**) e distribuição automática de endereços (**DHCP**).

## 🎯 Objetivos do Laboratório
* Planejar e segmentar o bloco `192.168.1.0` utilizando máscaras de tamanho variável (**VLSM / CIDR**).
* Configurar roteamento dinâmico utilizando o protocolo **OSPF** (Single Area - Area 0).
* Automatizar o endereçamento dos hosts finais configurando servidores **DHCP** nos roteadores Cisco.
* Validar a conectividade ponta a ponta entre sub-redes distintas.

---

## 📊 Tabela de Endereçamento (VLSM)

| Segmento / Rede | Endereço de Rede | Máscara (CIDR) | Wildcard (OSPF) | Gateway / Interfaces | Faixa de Hosts Válidos | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **LAN Esquerda** | `192.168.1.0` | `/29` (`255.255.255.248`) | `0.0.0.7` | **Router0 (`Gig0/0/0`):** `.1` | `.2` até `.6` | `.7` |
| **Link WAN (R0 ↔ R2)** | `192.168.1.8` | `/30` (`255.255.255.252`) | `0.0.0.3` | **Router0 (`Gig0/0/1`):** `.9`<br>**Router2 (`Gig0/0/1`):** `.10` | `.9` e `.10` | `.11` |
| **LAN Direita** | `192.168.1.16` | `/29` (`255.255.255.248`) | `0.0.0.7` | **Router2 (`Gig0/0/0`):** `.17` | `.18` até `.22` | `.23` |

---

## ⚙️ Configurações Aplicadas (Cisco IOS)

### Router0 (Matriz / Esquerda)
```ios
enable
configure terminal

! Configuração do Servidor DHCP
ip dhcp excluded-address 192.168.1.1
ip dhcp pool LAN_ESQUERDA
 network 192.168.1.0 255.255.255.248
 default-router 192.168.1.1
 dns-server 8.8.8.8
 exit

! Configuração do Roteamento Dinâmico OSPF
router ospf 1
 network 192.168.1.0 0.0.0.7 area 0
 network 192.168.1.8 0.0.0.3 area 0
 end
write
```

### Router2 (Filial / Direita)
```ios
enable
configure terminal

! Configuração do Servidor DHCP
ip dhcp excluded-address 192.168.1.17
ip dhcp pool LAN_DIREITA
 network 192.168.1.16 255.255.255.248
 default-router 192.168.1.17
 dns-server 8.8.8.8
 exit

! Configuração do Roteamento Dinâmico OSPF
router ospf 1
 network 192.168.1.16 0.0.0.7 area 0
 network 192.168.1.8 0.0.0.3 area 0
 end
write
```

---

## ✅ Validação e Testes Realizados
* **Vizinhança OSPF (`show ip ospf neighbor`):** Adjacência estabelecida com sucesso no estado `FULL` entre `Router0` e `Router2`.
* **Tabela de Roteamento (`show ip route`):** Rotas remotas aprendidas dinamicamente via OSPF (marcadas com o código `O`).
* **Concessão DHCP (`show ip dhcp binding`):** Todos os hosts receberam IP, máscara, gateway e DNS automaticamente via processo DORA.
* **Conectividade (`ping` / PDU):** Comunicação ponta a ponta validada com 100% de sucesso entre os PCs da LAN Esquerda e da LAN Direita.

---

## 🛠️ Tecnologias e Ferramentas
* **Cisco Packet Tracer**
* **Protocolos:** IPv4, CIDR/VLSM, OSPF, DHCP, ICMP
