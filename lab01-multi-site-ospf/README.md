# 🌐 Laboratório 01: 
_Lab01-infra-corporativo_

- Foi simulado uma estrutura de uma empresa e sua filial, em cenários reais a estrutura seria mais complexa e compostas por equipamentos como firewalls, talvez sistemas de telefonia (vinculados a rede), entre outras coisas, mas para simplificar o aprendizado e torna-lo mais abrangente foi feito dessa forma mais simples.

## 🎯 Objetivos Técnicos
O objetivo deste laboratório é projetar e configurar uma infraestrutura de rede funcional que garanta:
- Redundância/Spanning Tree (STP) básica para evitar loops em links redundantes.
- Organização de tráfego local via VLANs (Vendas, TI e Gerência).
- Comunicação inter-VLAN utilizando a técnica *Router-on-a-Stick*.
- Roteamento dinâmico entre localidades via **OSPF (Single Area 0)**.
- Distribuição automática de endereços IP via **DHCP Relay**.
- Controle de acesso básico e segurança de borda utilizando **ACLs**.
- Tradução de endereços (**NAT/PAT**) para acesso à Internet simulada.
- Acesso Remoto Seguro (SSH) e Port-Security nos Switches (para demonstrar boas práticas de hardening).


## 📐 Topologia da Rede
A rede é estruturada em dois sites principais (Matriz e Filial) interconectados por um link serial/Ethernet ponto-a-ponto, com um ponto de saída centralizado para a Internet simulada (ISP).

- **Matriz (HQ):** Roteador R1-HQ conectado ao Switch principal SW-HQ via link Trunk (802.1Q). Atende às VLANs de Vendas e TI.
- **Filial (Branch):** Roteador R2-Branch conectado ao SW-Branch.
- **Link WAN:** Conexão dedicada ponto-a-ponto entre R1-HQ e R2-Branch na sub-rede 10.0.0.0/30 rodando OSPF.
- **Internet (ISP):** Roteador R-ISP conectado ao R1-HQ, atuando como destino final default route (0.0.0.0/0).

<img width="1321" height="743" alt="image" src="https://github.com/user-attachments/assets/3c7b5401-1673-4a44-b0aa-e0791aea1117" />

*NOTA:*perceba que o R2-branch não passa pela internet, isso é proposital, essa empresa comprou um link dedicado para a sede, embora isso seja bem raro no mundo real ;)

## 📊 Tabela de Endereçamento e VLANs

A rede utiliza o bloco privado `192.168.0.0/16` para as LANs e `10.0.0.0/30` para a interconexão WAN.

| Dispositivo | Interface | Endereço IP | Máscara | Função / Sub-rede |
| :--- | :--- | :--- | :--- | :--- |
| **R1-HQ** | Gi0/0.10 | 192.168.10.1 | 255.255.255.0 | Gateway VLAN 10 (Vendas) |
| **R1-HQ** | Gi0/0.20 | 192.168.20.1 | 255.255.255.0 | Gateway VLAN 20 (TI) |
| **R1-HQ** | Gi0/1 | 10.0.0.1 | 255.255.255.252 | Link WAN (HQ -> Branch) |
| **R1-HQ** | Gi0/2 | 200.100.10.2 | 255.255.255.252 | Link ISP (Público / NAT) |
| **R2-Branch**| Gi0/0 | 192.168.30.1 | 255.255.255.0 | Gateway VLAN 30 (Filial) |
| **R2-Branch**| Gi0/1 | 10.0.0.2 | 255.255.255.252 | Link WAN (Branch -> HQ) |
| **Servidor DHCP**| Fa10 | 192.168.20.10 | 255.255.255.0 | Servidor central de IPs (VLAN 20) |


## Tecnologias Utilizadas

- **Simulação & Modelagem:** Cisco Packet Tracer 8.x
- **Roteamento:** OSPF (Area 0), Router-on-a-Stick (Inter-VLAN Routing), Static Default Route.
- **Switching:** 802.1Q Trunking, VLANs, Spanning Tree Protocol (STP), Port-Security.
- **Serviços de Infraestrutura:** DHCP Relay (`ip helper-address`), NAT/PAT (Overload), SSH (v2).
- **Segurança:** ACLs Estendidas e Padrão para filtragem de tráfego.


## ⚙️ Implementação das Configurações

### 1. Switching e Ajustes de Camada 2 (SW-HQ e SW-Branch)
Criação de VLANs e entroncamento Trunk 802.1Q permitindo a passagem do tráfego das redes de Vendas e TI:

```Cisco CLI
!Configuração no SW-HQ
vlan 10
 name Vendas
vlan 20
 name TI

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20

interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20

!Configuração no SW-Branch
vlan 30
 name Filial

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30

interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 30
```

### 2. Configuração de Trunking e Inter-VLAN (R1-HQ e SW-HQ)
Para viabilizar a comunicação entre VLANs, a interface física foi subdividida em sub-interfaces lógicas atreladas ao encapsulamento 802.1Q:

```cisco
! Configuração das Sub-interfaces e DHCP Relay no R1-HQ
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.20.10
 ip nat inside
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip nat inside
!
interface GigabitEthernet0/0
 no shutdown

 ```
### 3. Configuração de Roteamento Dinâmico OSPF (Area 0)
Interconexão entre a Matriz (R1-HQ) e a Filial (R2-Branch) via OSPF Single Area com anúncio de rota padrão para a borda:

```Cisco CLI
! Configuração OSPF no R1-HQ (Matriz)
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate

! Configuração OSPF no R2-Branch (Filial)
router ospf 1
 router-id 2.2.2.2
 network 192.168.30.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0

 ```
### 4. Tradução de Endereços de Borda (NAT/PAT Overload)
Mapeamento de todos os endereços privados internos (192.168.0.0/16) para o IP público de saída na interface com o provedor simulado:

```Cisco CLI
! Definição da Access List de tráfego interno elegível para NAT
access-list 1 permit 192.168.0.0 0.0.255.255

! Aplicação do PAT Overload na interface WAN/ISP
interface GigabitEthernet0/2
 ip address 200.100.10.2 255.255.255.252
 ip nat outside
 no shutdown

ip nat inside source list 1 interface GigabitEthernet0/2 overload
ip route 0.0.0.0 0.0.0.0 200.100.10.1

```

## ✅ Testes e Validação

- [x] Conectividade Local e Remota: `ping` bem-sucedido entre estações da VLAN 10 (Vendas) e VLAN 30 (Filial).

```Cisco CLI
! Teste de conectividade entre maquina
ping 192.168.30.100
```
<img width="1297" height="766" alt="image" src="https://github.com/user-attachments/assets/a7d20d1c-2102-4b5f-901b-b86c7d5b568a" />

- [x] Concessão de IP Dinâmico: Verificação do recebimento de IP via DHCP nos clientes da VLAN 10 a partir do servidor localizado na VLAN 20.

```Cisco CLI
! Teste de concessão de IP Dinâmico
ipconfig /release
ipconfig /renew
! Verificação
ipconfig
```
<img width="1305" height="776" alt="image" src="https://github.com/user-attachments/assets/c995bb37-804a-4213-a129-3ffc90963cad" />

- [x] Tabela de Roteamento: Checagem da tabela via `show ip route ospf` confirmando o aprendizado das rotas remotas.

```Cisco CLI
! Verificação de conectividade OSPF (R1-HQ)
show ip route
```
<img width="1305" height="776" alt="image" src="https://github.com/user-attachments/assets/dde2897c-1926-4405-8012-3ac6cf03766b" />

- [x] NAT Operacional: Validação da tradução de endereços via `show ip nat translations` durante acessos à Internet simulada.

```Cisco CLI
! Simulando uma conexão constante com uma página web com ping em cada departamento
ping -n 30 200.100.20.10
! Conferencia das traduções com NAT
show ip nat translations
```
<img width="1305" height="776" alt="image" src="https://github.com/user-attachments/assets/eda5085b-1334-4a10-b946-a253f0aff7da" />
<img width="595" height="106" alt="image" src="https://github.com/user-attachments/assets/4eec323d-7548-463b-a3cc-21509e2e720a" />


## 🛠️ Problemas e Soluções
**Problemas enfrentados durante a criação do projeto:** Dispositivos da VLAN 10 não recebiam IP dinâmico do servidor DHCP na VLAN 20.

**Causa:** O tráfego de broadcast do DHCP foi descartado pelo Roteador na fronteira da VLAN.

**Solução:** Configurado o comando ip helper-address 192.168.20.10 na sub-interface Gi0/0.10, convertendo a requisição DHCP de Broadcast para Unicast em direção ao servidor.


## 📚 Aprendizados

Consolidação do funcionamento do DHCP Relay e conversão de pacotes broadcast para unicast através de roteadores.

Ajuste e validação de NAT/PAT de borda combinados com a rota default para saída à Internet.

Importância do Router-on-a-Stick para isolar e controlar a comunicação de segundo nível (Camada 2) antes do encaminhamento de Camada 3.
