# 🌐 Laboratório 03: NAT/PAT, Borda de Rede e DMZ
*Enterprise Edge Security — CCNA 200-301*

## 📌 Visão Geral

Este laboratório tem como objetivo implementar uma infraestrutura de borda corporativa (*Enterprise Edge*), abordando técnicas de tradução de endereços IPv4, segmentação de redes e controle de tráfego entre uma rede interna e uma rede externa simulada.

O cenário representa uma empresa que disponibiliza um servidor Web para acesso público, enquanto mantém suas estações de trabalho protegidas e isoladas dos serviços expostos à Internet.

A implementação utiliza **NAT Estático (1:1)** para publicação do servidor Web, **PAT Overload** para permitir que múltiplos dispositivos internos compartilhem um único endereço IPv4 público e **ACLs Estendidas** para controlar o tráfego que chega à infraestrutura corporativa.

Também é implementada uma **DMZ (Demilitarized Zone)**, utilizando uma VLAN dedicada para hospedar o servidor público, separando-o logicamente da rede de usuários.

O provedor de Internet é representado por um segundo roteador, permitindo simular tanto a navegação de dentro para fora quanto o acesso externo ao servidor publicado.

---

## 🎯 Objetivos Técnicos

- **NAT Estático (1:1):** Publicação de um servidor Web interno por meio de um endereço IPv4 público.
- **PAT Overload:** Tradução de múltiplos endereços privados utilizando o endereço da interface externa do roteador.
- **Segmentação DMZ:** Isolamento de servidores públicos em uma VLAN independente da rede de usuários.
- **Roteamento de Borda:** Implementação de rota padrão estática em direção ao ISP.
- **Roteamento de Retorno:** Configuração de rota estática no provedor para alcançar o endereço público utilizado pelo NAT estático.
- **ACLs Estendidas:** Controle do tráfego de entrada, permitindo somente os serviços públicos necessários e o tráfego de retorno previsto.
- **Diagnóstico de NAT:** Inspeção das traduções e validação da conectividade utilizando comandos Cisco IOS.

---

## 📐 Topologia da Rede

A infraestrutura é composta por uma rede corporativa interna, uma zona DMZ e uma rede externa simulada por meio de um provedor de Internet.

<img width="988" height="550" alt="image" src="https://github.com/user-attachments/assets/3a427bb0-9c3d-423c-a527-ff8109d76847" />

### Componentes da infraestrutura

- **R1-EDGE:** Roteador de borda responsável pelo roteamento entre VLANs, NAT/PAT e aplicação de ACLs.
- **SW-LAN:** Switch Catalyst 2960 responsável pela segmentação da rede interna por meio de VLANs.
- **R-ISP:** Roteador que representa o provedor de Internet, realizando o encaminhamento entre a rede corporativa e a rede externa simulada.
- **PC-LAN:** Estação de trabalho pertencente à rede interna, utilizada para testar a conectividade externa por meio do PAT.
- **Server-WEB:** Servidor hospedado na DMZ, responsável por disponibilizar os serviços HTTP e HTTPS para clientes externos.
- **Client-External:** Estação localizada na rede externa, utilizada para simular o acesso de usuários da Internet ao servidor Web publicado.

## 📊 Tabela de Endereçamento e VLANs

Foram utilizados blocos de endereços reservados para documentação e exemplos de redes, evitando utilizar endereços públicos pertencentes a terceiros.

### Rede corporativa e DMZ

| Dispositivo | Interface | Endereço IP | Máscara | Função |
|---|---|---|---|---|
| R1-EDGE | Gi0/0.10 | 192.168.10.1 | 255.255.255.0 | Gateway da VLAN 10 |
| R1-EDGE | Gi0/0.50 | 192.168.50.1 | 255.255.255.0 | Gateway da DMZ |
| PC-LAN | Fa0 | 192.168.10.10 | 255.255.255.0 | Estação interna |
| Server-WEB | Fa0 | 192.168.50.10 | 255.255.255.0 | Servidor Web da DMZ |

### Rede WAN e Internet simulada

| Dispositivo | Interface | Endereço IP | Máscara | Função |
|---|---|---|---|---|
| R1-EDGE | Gi0/1 | 203.0.113.2 | 255.255.255.252 | Interface externa |
| R-ISP | Gi0/0 | 203.0.113.1 | 255.255.255.252 | Gateway do link WAN |
| R-ISP | Gi0/1 | 198.51.100.1 | 255.255.255.0 | Gateway da rede externa |
| Client-External | Fa0 | 198.51.100.10 | 255.255.255.0 | Cliente externo |

### Endereços utilizados no NAT

| Tipo | Endereço | Descrição |
|---|---|---|
| NAT Estático | 192.168.50.10 | Endereço privado do servidor |
| NAT Estático | 203.0.113.10 | Endereço público publicado para o servidor |
| PAT Overload | 203.0.113.2 | Endereço público compartilhado pelos clientes internos |

**Observação:** Os blocos `203.0.113.0/24` e `198.51.100.0/24` pertencem a faixas reservadas para documentação (TEST-NET). Neste laboratório, representam endereços públicos fictícios em um ambiente isolado do Packet Tracer.

---

## 🛠️ Tecnologias e Protocolos Utilizados

- **Simulação e Modelagem:** Cisco Packet Tracer 8.x.
- **Roteamento:** Roteamento entre VLANs (Router-on-a-Stick) e rota padrão estática.
- **Switching:** VLANs, Trunking 802.1Q e Spanning Tree Protocol.
- **Tradução de Endereços:** Static NAT (1:1) e PAT Overload.
- **Segurança:** ACLs Estendidas e segmentação de rede por DMZ.
- **Serviços:** HTTP e HTTPS.

---

## ⚙️ Implementação das Configurações

### 1. Configuração do SW-LAN — Switching e Segmentação

Inicialmente, são criadas as VLANs responsáveis por separar a rede de usuários da zona DMZ.

- VLAN 10: LAN corporativa.
- VLAN 50: DMZ.

As 	portas de acesso são associadas às respectivas VLANs, enquanto a interface GigabitEthernet0/1 é configurada como trunk para transportar o tráfego entre o switch e o roteador.

**Configuração completa do SW-LAN:**

```cisco
enable
configure terminal

hostname SW-LAN

! Criação das VLANs
vlan 10
 name LAN-CORPORATIVA
exit

vlan 50
 name DMZ
exit

! Porta conectada ao PC-LAN
interface FastEthernet0/1
 description CONEXAO-PC-LAN
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

! Portas inativas
interface range FastEthernet0/2 - 23
 description PORTA-INATIVA
 shutdown
exit

! Porta conectada ao Server-WEB
interface FastEthernet0/24
 description CONEXAO-SERVER-WEB-DMZ
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

! Trunk entre o switch e o roteador
interface GigabitEthernet0/1
 description TRUNK-PARA-R1-EDGE
 switchport mode trunk
 switchport trunk allowed vlan 10,50
 no shutdown
exit

! Desativação da interface não utilizada
interface GigabitEthernet0/2
 description PORTA-INATIVA
 shutdown
exit

end
write memory
```

**Validação do switch:**

```cisco
show vlan brief
show interfaces trunk
show interfaces status
´´´
<img width="615" height="795" alt="image" src="https://github.com/user-attachments/assets/e62d3005-7add-43b8-92cf-e9c38f13c3a4" />

´´´
show spanning-tree
```
<img width="615" height="689" alt="image" src="https://github.com/user-attachments/assets/0a7fbef6-9bc4-499f-82cf-7c67fed0526f" />

---

### 2. Configuração do R1-EDGE — Interfaces e Roteamento Inter-VLAN

O roteador será responsável pela comunicação entre a rede corporativa e a DMZ.

A técnica *Router-on-a-Stick* permite utilizar uma única interface física conectada ao switch para atender às duas VLANs, utilizando subinterfaces com encapsulamento IEEE 802.1Q.

**Configuração das interfaces:**

```cisco
enable
configure terminal

hostname R1-EDGE

! Interface física conectada ao switch
interface GigabitEthernet0/0
 description TRUNK-PARA-SW-LAN
 no ip address
 no shutdown
exit

! Gateway da LAN corporativa - VLAN 10
interface GigabitEthernet0/0.10
 description GATEWAY-LAN
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
exit

! Gateway da DMZ - VLAN 50
interface GigabitEthernet0/0.50
 description GATEWAY-DMZ
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
 ip nat inside
exit

! Interface externa conectada ao ISP
interface GigabitEthernet0/1
 description LINK-WAN-PARA-ISP
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
exit

end
write memory
```

A utilização de `ip nat inside` identifica as interfaces pertencentes ao domínio interno da tradução, enquanto `ip nat outside` identifica a interface voltada ao provedor.

**Validação:**

```cisco
show ip interface brief
show running-config
```
<img width="612" height="963" alt="image" src="https://github.com/user-attachments/assets/3af9257b-037f-4819-b23d-aac782545675" />
<img width="612" height="963" alt="image" src="https://github.com/user-attachments/assets/132d1d7e-2b29-4cfe-9b1f-7cf358d763ae" />

---

### 3. Configuração do NAT Estático — Publicação do Servidor Web

O NAT Estático realiza um mapeamento permanente entre um endereço IPv4 privado e um endereço IPv4 público.

Neste cenário, o servidor Web localizado na DMZ utiliza o endereço privado `192.168.50.10`, que será publicado externamente por meio do endereço `203.0.113.10`.

**Configuração no R1-EDGE:**

```cisco
configure terminal

! Mapeamento estático 1:1 do servidor Web
ip nat inside source static 192.168.50.10 203.0.113.10

end
write memory
```

Após essa configuração, solicitações destinadas ao endereço público `203.0.113.10` poderão ser traduzidas para o endereço privado do servidor Web.

O NAT Estático não representa, por si só, uma autorização de acesso. O controle do tráfego será complementado pela ACL de borda apresentada posteriormente.

**Validação:**

```cisco
show ip nat translations
show ip nat statistics
```
<img width="612" height="166" alt="image" src="https://github.com/user-attachments/assets/238db2d2-cce3-44c0-8be0-92d2bf6b6100" />

A tabela de traduções deverá apresentar o mapeamento estático entre os endereços global e local do servidor.

---

### 4. Configuração do PAT Overload — Acesso da LAN à Internet

O PAT (*Port Address Translation*) permite que múltiplos dispositivos compartilhem um único endereço IPv4, diferenciando suas conexões por meio dos números de porta.

Neste laboratório, somente a rede corporativa da VLAN 10 será incluída na regra de PAT.

**Configuração no R1-EDGE:**

```cisco
configure terminal

! Identificação da rede autorizada a utilizar o PAT
access-list 1 permit 192.168.10.0 0.0.0.255

! Tradução utilizando o endereço da interface externa
ip nat inside source list 1 interface GigabitEthernet0/1 overload

end
write memory
```

A ACL padrão 1 identifica os endereços de origem que poderão utilizar a tradução.

O parâmetro `overload` habilita o compartilhamento do endereço IP externo, utilizando informações das conexões para diferenciar os fluxos.

---

### 5. Configuração da Rota Padrão no R1-EDGE

Para permitir que a rede corporativa alcance a rede externa, o roteador precisa encaminhar destinos desconhecidos ao gateway do provedor.

**Configuração no R1-EDGE:**

```cisco
configure terminal

! Rota padrão direcionada ao ISP
ip route 0.0.0.0 0.0.0.0 203.0.113.1

end
write memory
```

Essa rota determina que o tráfego destinado a redes não conhecidas seja encaminhado ao roteador R-ISP.

**Validação:**

```cisco
show ip route
show ip route 0.0.0.0
```
<img width="608" height="314" alt="image" src="https://github.com/user-attachments/assets/b62890de-2dc7-4c58-aa47-6e65f916efd0" />

A tabela de roteamento deverá apresentar uma rota padrão estática identificada por `S*`.

---

### 6. Configuração da ACL de Borda — Proteção do Acesso Externo

A interface externa do R1-EDGE precisa controlar as conexões recebidas do provedor.

A política implementada permite:

- Acesso HTTP ao servidor Web publicado.
- Acesso HTTPS ao servidor Web publicado.
- Pacotes TCP de retorno de conexões iniciadas pela rede interna, identificados pela palavra-chave `established`.
- Respostas ICMP do tipo echo-reply destinadas ao endereço utilizado pelo PAT.

As demais conexões recebidas serão descartadas.

**Configuração no R1-EDGE:**

```cisco
configure terminal

ip access-list extended ACL-WAN-IN

 ! Permite acesso HTTP ao servidor publicado
 permit tcp any host 203.0.113.10 eq 80

 ! Permite acesso HTTPS ao servidor publicado
 permit tcp any host 203.0.113.10 eq 443

 ! Permite tráfego TCP de retorno das conexões iniciadas internamente
 permit tcp any host 203.0.113.2 established

 ! Permite respostas a testes ICMP iniciados pela rede interna
 permit icmp any host 203.0.113.2 echo-reply

 ! Bloqueia os demais tráfegos recebidos
 deny ip any any

exit

! Aplicação da ACL na interface externa
interface GigabitEthernet0/1
 ip access-group ACL-WAN-IN in
exit

end
write memory
```

**Importante:** A palavra-chave `established` realiza uma verificação simplificada das flags ACK ou RST do TCP. Ela não transforma a ACL em um firewall com inspeção de estado completa. Da mesma forma, a regra ICMP permite respostas echo-reply, mas não oferece controle de estado sobre todos os tipos de tráfego.

A ACL é uma filtragem estática e não substitui mecanismos de firewall com inspeção de conexões.

**Validação:**

```cisco
show access-lists ACL-WAN-IN
show ip interface GigabitEthernet0/1
```
<img width="609" height="641" alt="image" src="https://github.com/user-attachments/assets/006bffb2-e3e2-41ee-bf8d-b2b0685953aa" />

A saída deverá confirmar a existência das regras e a aplicação da ACL no sentido de entrada da interface externa.

---

### 7. Configuração do R-ISP — Simulação do Provedor de Internet

O R-ISP representa o provedor de serviços e possui duas interfaces:

- GigabitEthernet0/0: conectada à interface externa do R1-EDGE.
- GigabitEthernet0/1: conectada à rede externa onde está localizado o Client-External.

Além do endereçamento das interfaces, será necessária uma rota específica para o endereço público utilizado na publicação do servidor Web.

**Configuração completa do R-ISP:**

```cisco
enable
configure terminal

hostname R-ISP

! Link conectado ao roteador corporativo
interface GigabitEthernet0/0
 description LINK-PARA-R1-EDGE
 ip address 203.0.113.1 255.255.255.252
 no shutdown
exit

! Rede externa simulada
interface GigabitEthernet0/1
 description REDE-CLIENTES-EXTERNOS
 ip address 198.51.100.1 255.255.255.0
 no shutdown
exit

! Rota para o endereço público do servidor publicado
ip route 203.0.113.10 255.255.255.255 203.0.113.2

end
write memory
```

A rota estática `/32` é necessária porque o endereço `203.0.113.10`, utilizado no NAT Estático, não pertence à sub-rede diretamente conectada entre os dois roteadores (`203.0.113.0/30`).

Com essa configuração, o ISP encaminhará as solicitações destinadas ao endereço público do servidor para o R1-EDGE.

**Validação:**

```cisco
show ip interface brief
show ip route
```
<img width="609" height="367" alt="image" src="https://github.com/user-attachments/assets/326bc644-8b14-4681-9826-97115bd4553d" />

A tabela de roteamento deverá apresentar uma rota estática para `203.0.113.10/32`, apontando para `203.0.113.2`.

---

### 8. Configuração dos Dispositivos Finais

Os dispositivos finais precisam possuir endereçamento IPv4 compatível com suas respectivas redes.

#### PC-LAN — Estação interna

Em `Desktop > IP Configuration`, configurar:

| Parâmetro | Valor |
|---|---|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| DNS Server | Não necessário para os testes por IP |

Essa estação representa um usuário da rede corporativa e será utilizada para validar o funcionamento do PAT.

#### Server-WEB — Servidor hospedado na DMZ

Em `Desktop > IP Configuration`, configurar:

| Parâmetro | Valor |
|---|---|
| IP Address | 192.168.50.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.50.1 |
| DNS Server | Não necessário para os testes por IP |

**Ativação dos serviços HTTP e HTTPS:**

1. Acessar o dispositivo Server-WEB.
2. Abrir a aba `Services`.
3. Selecionar `HTTP`.
4. Ativar o serviço HTTP.
5. Ativar o serviço HTTPS, caso disponível na versão utilizada do Packet Tracer.

O servidor deverá disponibilizar uma página Web para permitir a realização dos testes de acesso externo.

É possível personalizar a página inicial para identificar o servidor e o laboratório, facilitando a demonstração do resultado.

#### Client-External — Cliente externo

Em `Desktop > IP Configuration`, configurar:

| Parâmetro | Valor |
|---|---|
	| IP Address | 198.51.100.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 198.51.100.1 |
| DNS Server | Não necessário para os testes por IP |

Essa estação representa um cliente localizado fora da infraestrutura corporativa, permitindo testar a publicação do servidor Web.

---

## ✅ Testes e Validação

Após concluir as configurações, devem ser realizados testes para verificar a comunicação entre os dispositivos, a tradução dos endereços e o funcionamento das políticas de segurança.

### 1. Conectividade entre LAN e DMZ

No PC-LAN, executar:

```text
ping 192.168.10.1
ping 192.168.50.1
ping 192.168.50.10
```
<img width="613" height="579" alt="image" src="https://github.com/user-attachments/assets/acd85297-ce9b-4570-aefd-422695806c07" />

### 2. Validação do PAT Overload

No PC-LAN, executar:

```text
ping 198.51.100.10
```

Durante o teste, acessar o R1-EDGE e executar:

```cisco
show ip nat translations
show ip nat statistics
```
<img width="613" height="377" alt="image" src="https://github.com/user-attachments/assets/3b8cef26-9f44-4139-a310-58298f2cc358" />

### 3. Validação do NAT Estático

No Client-External, abrir:

`Desktop > Web Browser`

Acessar:

```text
http://203.0.113.10
```
<img width="694" height="708" alt="image" src="https://github.com/user-attachments/assets/b78b536f-9716-44e1-92ca-230c75fcdb43" />

O teste demonstra o encaminhamento da solicitação externa até o servidor interno por meio do mapeamento estático.

### 4. Inspeção das Traduções NAT

No R1-EDGE:

```cisco
show ip nat translations
show ip nat statistics
```
<img width="639" height="269" alt="image" src="https://github.com/user-attachments/assets/23f99f48-5681-43e5-a96a-a8beb108d2cb" />

A tabela deverá permitir identificar:

- Endereço local privado do servidor Web.
- Endereço global público publicado para o servidor.
- Endereço privado da estação interna.
- Endereço global utilizado pelo PAT.


Verificar os contadores de correspondência das regras.


---

## 📚 Aprendizados

- Diferenças práticas entre NAT Estático e PAT Overload, incluindo seus cenários de utilização.
- Funcionamento do processo de tradução de endereços IPv4 em uma infraestrutura corporativa.
- Implementação de uma DMZ utilizando VLANs e subinterfaces 802.1Q.
- Importância das rotas de retorno para a publicação de serviços em redes externas.
- Utilização de ACLs Estendidas para restringir conexões recebidas na borda da rede.
- Identificação e diagnóstico de problemas de conectividade e tradução utilizando comandos de monitoramento Cisco IOS.
- Compreensão do funcionamento de uma arquitetura básica de borda corporativa conectada a um provedor de Internet.

