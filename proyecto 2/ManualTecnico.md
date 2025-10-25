
````markdown
# 📘 Manual Técnico de Redes – Edificios DIGA, Biblioteca, S11 y S12
**Autor:** Raúl David Yoque Sum  
**Carnet:** 202103988  
**Curso:** Redes de Computadoras 1  
**Año:** 2025  
---

## 🧩 1. Resumen General
Este manual documenta la implementación de las redes de los edificios **DIGA**, **Biblioteca Central**, **S11** y **S12**, diseñadas bajo un esquema de **VLANs, HSRP, VTP y ACLs** en **Cisco Packet Tracer**.

Cada red utiliza **subneteo con VLSM**, **dominio VTP = 202103988**, y **contraseña usac2025**.  
Las configuraciones incluyen **redundancia HSRP**, **troncales**, **enrutamiento entre VLANs**, y **ACLs de segmentación** para aislamiento lógico de las áreas.

---

## 🧱 2. Edificio DIGA

### 📊 Esquema de VLANs y Subredes
| VLAN | Área | Subred | Máscara | Gateway (VIP) | MS1 | MS2 |
|------|------|---------|-----------|---------------|------|------|
| 46 | Admin | 192.168.88.0/25 | 255.255.255.128 | 192.168.88.1 | .2 | .3 |
| 36 | Vigilancia | 192.168.88.128/27 | 255.255.255.224 | 192.168.88.129 | .130 | .131 |
| 16 | Estudiantes | 192.168.88.160/29 | 255.255.255.248 | 192.168.88.161 | .162 | .163 |
| 26 | Docentes | 192.168.88.168/29 | 255.255.255.248 | 192.168.88.169 | .170 | .171 |

### 🧠 Direccionamiento de Hosts
| Dispositivo | VLAN | IP | Máscara | Gateway |
|--------------|------|----|----------|----------|
| Admin1 | 46 | 192.168.88.10 | 255.255.255.128 | 192.168.88.1 |
| Admin2 | 46 | 192.168.88.11 | 255.255.255.128 | 192.168.88.1 |
| Admin3 | 46 | 192.168.88.12 | 255.255.255.128 | 192.168.88.1 |
| Admin4 | 46 | 192.168.88.13 | 255.255.255.128 | 192.168.88.1 |
| Admin Server | 46 | 192.168.88.20 | 255.255.255.128 | 192.168.88.1 |
| Vigilancia2 | 36 | 192.168.88.132 | 255.255.255.224 | 192.168.88.129 |
| Estudiantes Server | 16 | 192.168.88.164 | 255.255.255.248 | 192.168.88.161 |
| Docentes Server | 26 | 192.168.88.172 | 255.255.255.248 | 192.168.88.169 |

---

### ⚙️ MS1 – Multicapa (Primario)
```bash
hostname MS1
vtp domain 202103988
vtp password usac2025
vtp version 2
vtp mode client
ip routing

interface range gi0/1-3
 switchport mode trunk
 spanning-tree portfast trunk

interface vlan 46
 ip address 192.168.88.2 255.255.255.128
 standby version 2
 standby 46 ip 192.168.88.1
 standby 46 priority 110
 standby 46 preempt

interface vlan 36
 ip address 192.168.88.130 255.255.255.224
 standby version 2
 standby 36 ip 192.168.88.129
 standby 36 priority 110
 standby 36 preempt

interface vlan 16
 ip address 192.168.88.162 255.255.255.248
 standby version 2
 standby 16 ip 192.168.88.161
 standby 16 priority 110
 standby 16 preempt

interface vlan 26
 ip address 192.168.88.170 255.255.255.248
 standby version 2
 standby 26 ip 192.168.88.169
 standby 26 priority 110
 standby 26 preempt
````

---

### ⚙️ MS2 – Multicapa (Secundario)

```bash
hostname MS2
vtp domain 202103988
vtp password usac2025
vtp version 2
vtp mode client
ip routing

interface range gi0/1-3
 switchport mode trunk
 spanning-tree portfast trunk

interface vlan 46
 ip address 192.168.88.3 255.255.255.128
 standby version 2
 standby 46 ip 192.168.88.1
 standby 46 priority 100
 standby 46 preempt
...
```

---

## 🏛️ 3. Biblioteca Central

### 📊 VLANs

| VLAN | Área        | Hosts | Subred            | Máscara         | Gateway        |
| ---- | ----------- | ----- | ----------------- | --------------- | -------------- |
| 17   | Estudiantes | 75    | 192.158.07.0/25   | 255.255.255.128 | 192.158.07.1   |
| 27   | Docentes    | 35    | 192.158.07.128/26 | 255.255.255.192 | 192.158.07.129 |
| 37   | Vigilancia  | 30    | 192.158.07.192/27 | 255.255.255.224 | 192.158.07.193 |

### ⚙️ R0 – Router Primario

```bash
hostname R0
interface g0/0
 no shutdown
!
interface g0/0.17
 encapsulation dot1Q 17
 ip address 192.158.07.2 255.255.255.128
 standby version 2
 standby 17 ip 192.158.07.1
 standby 17 priority 110
 standby 17 preempt
!
interface g0/0.27
 encapsulation dot1Q 27
 ip address 192.158.07.130 255.255.255.192
 standby version 2
 standby 27 ip 192.158.07.129
 standby 27 priority 110
 standby 27 preempt
!
interface g0/0.37
 encapsulation dot1Q 37
 ip address 192.158.07.194 255.255.255.224
 standby version 2
 standby 37 ip 192.158.07.193
 standby 37 priority 110
 standby 37 preempt
```

---

## 🏢 4. Edificio S11

### 📊 VLANs y Subredes

| VLAN | Área        | Subred            | Máscara         | VIP            | R10  | R11  |
| ---- | ----------- | ----------------- | --------------- | -------------- | ---- | ---- |
| 26   | Docentes    | 172.148.88.0/25   | 255.255.255.128 | 172.148.88.1   | .2   | .3   |
| 16   | Estudiantes | 172.148.88.128/26 | 255.255.255.192 | 172.148.88.129 | .130 | .131 |
| 36   | Vigilancia  | 172.148.88.192/27 | 255.255.255.224 | 172.148.88.193 | .194 | .195 |
| 46   | Admin       | 172.148.88.224/28 | 255.255.255.240 | 172.148.88.225 | .226 | .227 |

### ⚙️ R10 – Primario

```bash
hostname R10
interface g0/0
 no shutdown
!
interface g0/0.26
 encapsulation dot1Q 26
 ip address 172.148.88.2 255.255.255.128
 standby version 2
 standby 26 ip 172.148.88.1
 standby 26 priority 110
 standby 26 preempt
...
```

### ⚙️ SW11 – VTP Server

```bash
hostname SW11
vtp domain 202103988
vtp password usac2025
vtp version 2
vtp mode server

vlan 16
vlan 26
vlan 36
vlan 46

interface range gi0/1-3
 switchport mode trunk
 spanning-tree portfast trunk
```

---

## 🏫 5. Edificio S12

### 📊 VLANs y Subredes

| VLAN | Área        | Subred            | Máscara         | VIP            | MS7  | MS8  |
| ---- | ----------- | ----------------- | --------------- | -------------- | ---- | ---- |
| 16   | Estudiantes | 192.128.88.0/25   | 255.255.255.128 | 192.128.88.1   | .2   | .3   |
| 26   | Docentes    | 192.128.88.128/26 | 255.255.255.192 | 192.128.88.129 | .130 | .131 |
| 36   | Vigilancia  | 192.128.88.192/27 | 255.255.255.224 | 192.128.88.193 | .194 | .195 |
| 46   | Admin       | 192.128.88.224/27 | 255.255.255.224 | 192.128.88.225 | .226 | .227 |

### ⚙️ MS7 – Activo HSRP

```bash
hostname MS7
ip routing
!
interface vlan 16
 ip address 192.128.88.2 255.255.255.128
 standby version 2
 standby 16 ip 192.128.88.1
 standby 16 priority 110
 standby 16 preempt
!
interface vlan 26
 ip address 192.128.88.130 255.255.255.192
 standby version 2
 standby 26 ip 192.128.88.129
 standby 26 priority 110
 standby 26 preempt
!
interface vlan 36
 ip address 192.128.88.194 255.255.255.224
 standby version 2
 standby 36 ip 192.128.88.193
 standby 36 priority 110
 standby 36 preempt
!
interface vlan 46
 ip address 192.128.88.226 255.255.255.224
 standby version 2
 standby 46 ip 192.128.88.225
 standby 46 priority 110
 standby 46 preempt
```

### ⚙️ Firewall5 – ACLs de Segmentación

```bash
hostname FIREWALL5
interface g0/0
 ip access-group ACL-S12-IN in
 no shutdown

ip access-list extended ACL-S12-IN
 deny ip 192.128.88.0 0.0.0.127 192.128.88.128 0.0.0.63
 deny ip 192.128.88.0 0.0.0.127 192.128.88.192 0.0.0.31
 deny ip 192.128.88.0 0.0.0.127 192.128.88.224 0.0.0.31
 deny ip 192.128.88.128 0.0.0.63 192.128.88.0 0.0.0.127
 deny ip 192.128.88.128 0.0.0.63 192.128.88.192 0.0.0.31
 deny ip 192.128.88.128 0.0.0.63 192.128.88.224 0.0.0.31
 permit ip any any
```

---

## 🧪 6. Verificación

### Comandos clave

```bash
show vtp status
show vlan brief
show interfaces trunk
show standby brief
show ip route
show spanning-tree summary
```

### Pruebas de conectividad

✅ Ping entre hosts de la **misma VLAN** → Debe responder
🚫 Ping entre hosts de **VLANs diferentes** → Bloqueado (ACL)
✅ Ping hacia el **gateway virtual (VIP)** → Debe responder

---

## 🧾 7. Conclusiones

* Se logró implementar **redes segmentadas por VLANs** en cada edificio.
* El protocolo **VTP** simplifica la gestión de VLANs y su propagación.
* El uso de **HSRP** garantiza redundancia y disponibilidad de gateway.
* Las **ACLs extendidas** en los firewalls permiten seguridad de capa 3, evitando tráfico inter-VLAN no autorizado.
* Las configuraciones cumplen los requerimientos de alta disponibilidad y segmentación lógica definidos para la red institucional.

---

**📍 Fin del documento**
*Manual Técnico de Redes – Raúl David Yoque Sum – Carnet 202103988*


