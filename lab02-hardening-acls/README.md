# 🛡️ Laboratório 02: Hardening de Switches e Controle de Acesso
*Segurança de Infraestrutura de Rede — Cisco CCNA 200-301*

## 📌 Visão Geral

Este laboratório tem como objetivo implementar mecanismos de segurança e hardening em uma infraestrutura de rede corporativa de pequeno porte, utilizando equipamentos Cisco.

O cenário simula uma empresa com uma estação administrativa, pertencente ao departamento de TI, e uma estação de usuário comum, com acesso limitado aos recursos administrativos da infraestrutura.

O projeto aborda mecanismos de proteção em Camada 2, gerenciamento remoto seguro, segmentação de redes e controle de acesso administrativo.

A implementação contempla:

- **Port-Security:** Restrição de endereços MAC por porta, utilizando Sticky MAC e política de violação Shutdown.
- **Gerenciamento Seguro:** Implementação de SSH v2 com autenticação local e desativação de Telnet.
- **Segmentação Administrativa:** Separação entre usuários, departamento de TI e gerenciamento dos equipamentos por meio de VLANs.
- **Controle de Acesso:** Aplicação de ACLs para restringir conexões SSH aos dispositivos de infraestrutura.
- **Hardening de Switches:** Desativação de interfaces não utilizadas e isolamento em uma VLAN dedicada (*Blackhole VLAN*).

---

## 🎯 Objetivos Técnicos

- Implementar segmentação lógica utilizando VLANs.
- Configurar uma VLAN dedicada ao gerenciamento dos equipamentos.
- Aplicar Port-Security com Sticky MAC.
- Implementar políticas de violação com Shutdown.
- Configurar SSH v2 com autenticação local e criptografia RSA.
- Desabilitar o acesso remoto via Telnet.
- Restringir conexões SSH aos equipamentos de infraestrutura utilizando ACLs.
- Desativar portas físicas não utilizadas.
- Criar uma VLAN isolada para interfaces inativas.
- Validar os mecanismos de segurança por meio de testes de acesso autorizado e não autorizado.

---

## 📐 Topologia da Rede

A infraestrutura é composta por um roteador Cisco 2911, um switch Catalyst 2960 e duas estações de trabalho.

A rede utiliza a arquitetura Router-on-a-Stick para permitir a comunicação entre as VLANs e centralizar o roteamento no equipamento de camada 3.

**Dispositivos utilizados:**

- **R1-Core:** Roteador responsável pelo roteamento entre VLANs e controle de acesso administrativo.
- **SW-Access:** Switch Catalyst 2960 responsável pela segmentação da rede, aplicação de Port-Security e gerenciamento de camada 2.
- **PC-Admin:** Estação do departamento de TI, autorizada a realizar o gerenciamento remoto dos equipamentos.
- **PC-User:** Estação de usuário comum, sem autorização para acessar administrativamente os dispositivos de infraestrutura.

### Representação

<img width="560" height="670" alt="image" src="https://github.com/user-attachments/assets/9cc6737d-fcf3-419f-8cd5-9e32085e6acf" />

---

## 📊 Tabela de Endereçamento e VLANs

### Segmentação lógica

| VLAN | Nome | Sub-rede | Gateway | Finalidade |
|---|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 | Usuários comuns |
| 20 | IT-ADMIN | 192.168.20.0/24 | 192.168.20.1 | Administração de TI |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 | Gerenciamento |
| 999 | BLACKHOLE | Sem IP | Não aplicável | Portas inativas |

_A VLAN 99 é utilizada exclusivamente para o gerenciamento dos equipamentos de rede. A VLAN 999 é reservada para o isolamento de interfaces não utilizadas._

### Endereçamento dos dispositivos

| Dispositivo | Interface | Endereço IP | Máscara | Função |
|---|---|---|---|---|
| R1-Core | Gi0/0.10 | 192.168.10.1 | 255.255.255.0 | Gateway VLAN 10 |
| R1-Core | Gi0/0.20 | 192.168.20.1 | 255.255.255.0 | Gateway VLAN 20 |
| R1-Core | Gi0/0.99 | 192.168.99.1 | 255.255.255.0 | Gateway VLAN 99 |
| SW-Access | VLAN 99 | 192.168.99.2 | 255.255.255.0 | Gerenciamento |
| PC-Admin | Fa0 | 192.168.20.50 | 255.255.255.0 | Estação administrativa |
| PC-User | Fa0 | 192.168.10.50 | 255.255.255.0 | Estação de usuário |

---

## 🧰 Tecnologias Utilizadas

- **Simulação:** Cisco Packet Tracer.
- **Equipamentos:** Cisco 2911 e Catalyst 2960.
- **Switching:** VLANs, SVI e 802.1Q Trunking.
- **Segurança de Camada 2:** Port-Security, Sticky MAC e Violation Shutdown.
- **Gerenciamento Remoto:** SSH v2, RSA, autenticação local e VTY.
- **Controle de Acesso:** ACLs Padrão e Estendidas.
- **Hardening:** Desativação de portas inativas, Blackhole VLAN e desativação de Telnet.
- **Roteamento:** Router-on-a-Stick e subinterfaces 802.1Q.

---

## ⚙️ Implementação das Configurações

### 1. Segmentação e Configuração das VLANs

Foram utilizadas VLANs distintas para separar os usuários comuns, o departamento de TI e o gerenciamento dos equipamentos.

**Criação das VLANs no SW-Access:**

```cisco
vlan 10
 name USERS
!
vlan 20
 name IT-ADMIN
!
vlan 99
 name MANAGEMENT
!
vlan 999
 name BLACKHOLE
```

**Configuração das portas de acesso:**

```cisco
interface FastEthernet0/1
 description CONEXAO-ESTACAO-TI
 switchport mode access
 switchport access vlan 20
!
interface FastEthernet0/2
 description CONEXAO-VENDAS
 switchport mode access
 switchport access vlan 10
```

**Configuração do trunk:**

```cisco
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
```

### 2. Configuração da VLAN de Gerenciamento

A VLAN 99 foi reservada para o gerenciamento remoto dos dispositivos de infraestrutura.

**Configuração da SVI no SW-Access:**

```cisco
interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.99.1
```

**Configuração do gateway no R1-Core:**

```cisco
interface GigabitEthernet0/0
 no shutdown
!
interface GigabitEthernet0/0.99
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
```

### 3. Implementação de Port-Security

O Port-Security foi utilizado para limitar a quantidade de endereços MAC autorizados nas portas de acesso.

A funcionalidade Sticky MAC permite que o switch aprenda dinamicamente os endereços MAC e os registre na configuração.

**Configuração nas portas de acesso:**

```cisco
interface FastEthernet0/1
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
!
interface FastEthernet0/2
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

Após o aprendizado dos endereços MAC, a configuração deve ser salva:

```cisco
copy running-config startup-config
```

### 4. Hardening de Acesso Remoto com SSH v2

O gerenciamento remoto dos equipamentos foi projetado para utilizar exclusivamente SSH, evitando o uso de Telnet, que transmite informações sem criptografia.

A autenticação utiliza usuários locais e chaves RSA.

**Configuração no SW-Access:**

```cisco
hostname SW-Access
ip domain-name empresa.local
!
username admin privilege 15 secret <SENHA_FORTE>
!
crypto key generate rsa modulus 2048
ip ssh version 2
!
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

**Configuração no R1-Core:**

```cisco
hostname R1-Core
ip domain-name empresa.local
!
username admin privilege 15 secret <SENHA_FORTE>
!
crypto key generate rsa modulus 2048
ip ssh version 2
!
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

A restrição de protocolos nas linhas VTY permite somente conexões SSH, eliminando a possibilidade de gerenciamento remoto via Telnet.

### 5. Controle de Acesso Administrativo por ACL

O objetivo é permitir que somente a estação administrativa (PC-Admin) consiga estabelecer conexões SSH com os equipamentos de infraestrutura.

O controle é realizado em dois pontos.

#### 5.1. Proteção do acesso SSH ao R1-Core

Uma ACL padrão é aplicada às linhas VTY do roteador, permitindo somente conexões originadas pelo endereço IP da estação administrativa.

```cisco
ip access-list standard ACL-SSH-ADMIN
 permit host 192.168.20.50
 deny any
!
line vty 0 15
 access-class ACL-SSH-ADMIN in
```

#### 5.2. Proteção do acesso SSH ao SW-Access

Uma ACL estendida é aplicada na saída da subinterface da VLAN 99, controlando o tráfego encaminhado em direção ao switch.

```cisco
ip access-list extended ACL-PROTECT-MGMT
 permit tcp host 192.168.20.50 host 192.168.99.2 eq 22
 deny tcp any host 192.168.99.2 eq 22
 permit ip any any
!
interface GigabitEthernet0/0.99
 ip access-group ACL-PROTECT-MGMT out
```

A primeira regra permite o gerenciamento SSH originado pelo PC-Admin.

A segunda regra bloqueia tentativas de conexão SSH originadas por outras estações.

A última regra preserva os demais tipos de tráfego, evitando bloqueios desnecessários da comunicação entre as redes.

### 6. Desativação e Isolamento de Interfaces Não Utilizadas

As portas físicas sem utilização foram destinadas à VLAN 999 e administrativamente desativadas.

Essa medida reduz a superfície de ataque e evita que interfaces disponíveis sejam utilizadas indevidamente para conexões à infraestrutura.

**Configuração no SW-Access:**

```cisco
vlan 999
 name BLACKHOLE
!
interface range FastEthernet0/3 - 24
 description PORTA-INATIVA
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface GigabitEthernet0/2
 description PORTA-INATIVA
 switchport mode access
 switchport access vlan 999
 shutdown
```

A VLAN 999 não possui SVI ou gateway e é reservada exclusivamente para o isolamento lógico das portas inativas.

---

## 🧪 Testes e Validação

A validação do laboratório deve contemplar o funcionamento dos mecanismos de segurança e o bloqueio de atividades não autorizadas.

### 1. Acesso SSH autorizado

A partir do PC-Admin:

```bash
ssh -l admin 192.168.99.1

<img width="489" height="171" alt="image" src="https://github.com/user-attachments/assets/a72971b3-75f9-4457-b2f9-478887458a30" />

ssh -l admin 192.168.99.2

<img width="479" height="191" alt="image" src="https://github.com/user-attachments/assets/a89b4d4c-45a6-424c-9bfc-bc9ff9901c0c" />

```

### 2. Bloqueio de SSH para usuários não autorizados

A partir do PC-User:

```bash
ssh -l admin 192.168.99.1
ssh -l admin 192.168.99.2
<img width="434" height="272" alt="image" src="https://github.com/user-attachments/assets/27ec4ed8-394c-4a14-8dff-1f13b4d47ed3" />
```
!Na tentativa de chegar até o SW-Access, os pacotes nme chegam até ele devido a lista de controle presente no roteador, por isso o resultado "remote host not reponding"

### 3. Bloqueio do Telnet

A partir do PC-Admin:

```bash
telnet 192.168.99.1
telnet 192.168.99.2

<img width="433" height="144" alt="image" src="https://github.com/user-attachments/assets/a51b68db-5201-4bb3-b029-f2c3e9f5fa7c" />

```

### 4. Teste de violação do Port-Security

Após o aprendizado do endereço MAC original, realizar uma alteração controlada do endereço MAC da estação conectada à porta Fa0/1.

**Resultado esperado:** identificação da violação e mudança da interface para o estado err-disabled.

---

## 🛠️ Problemas e Soluções

### Problema 1 — Interface em estado err-disabled

**Sintoma:** após a conexão de um dispositivo com endereço MAC diferente, a interface deixou de encaminhar tráfego.

**Causa:** o Port-Security identificou uma violação da política de endereços MAC permitidos.

**Solução:** após investigação e restauração do dispositivo autorizado, foi realizada a recuperação manual da interface:

```cisco
interface FastEthernet0/1
 shutdown
 no shutdown
```

### Problema 2 — Falha no gerenciamento remoto do switch

**Sintoma:** impossibilidade de estabelecer conexão administrativa a partir de outra VLAN.

**Causa:** necessidade de verificar o gateway padrão da SVI de gerenciamento, a conectividade entre VLANs e o encaminhamento 802.1Q.

**Solução:** verificar a configuração do endereço IP da SVI, do gateway padrão e do trunk.

```cisco
ip default-gateway 192.168.99.1
```

### Problema 3 — Controle de acesso SSH

**Sintoma:** necessidade de impedir que usuários comuns estabeleçam conexões administrativas com os equipamentos.

**Causa:** ausência de restrição adequada da origem das conexões SSH.

**Solução:** utilização combinada de ACL padrão nas linhas VTY do roteador e ACL estendida no encaminhamento para a VLAN de gerenciamento.

---

## 📚 Aprendizados

- Importância da segmentação lógica para separar usuários comuns, administração de TI e gerenciamento da infraestrutura.
- Funcionamento do Port-Security como mecanismo de controle de acesso físico às portas de switch.
- Utilização de Sticky MAC para aprendizado e registro de endereços autorizados.
- Aplicação de políticas de violação para interromper conexões não autorizadas.
- Importância do SSH v2 para proteger o gerenciamento remoto.
- Diferenças entre ACLs padrão e estendidas e suas aplicações no controle de acesso administrativo.
- Utilização de ACLs nas linhas VTY para restringir a origem das conexões administrativas.
- Importância da desativação de interfaces não utilizadas e da utilização de VLANs isoladas.
- Aplicação de procedimentos básicos de troubleshooting e recuperação de interfaces após incidentes de segurança.

---
