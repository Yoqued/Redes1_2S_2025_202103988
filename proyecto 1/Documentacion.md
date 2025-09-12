
# Proyecto 1 - Redes de Computadoras 1
**FIUComm (Red Empresarial Escalable con VLANs, VTP, STP y EtherChannel)**  
**Carné:** 202103988  
**Nombre:** Raúl David Yoque Sum  

---

## 1. Resumen Ejecutivo
Este proyecto implementa el diseño de una red empresarial escalable para **FIUComm Technologies**, segmentada con **VLANs**, administrada con **VTP**, redundante gracias a **STP** y con mayor ancho de banda por **EtherChannel**.  

Se configuró y validó en **Cisco Packet Tracer**, asegurando conectividad entre áreas, redundancia frente a fallos y administración centralizada de VLANs.

---

## 2. Competencias Desarrolladas
- Diseño de LANs segmentadas mediante VLANs.  
- Configuración de **VTP** en modo servidor, cliente y transparente.  
- Implementación de **STP (PVST)** para redundancia.  
- Configuración de **EtherChannel (LACP y PAgP)**.  
- Validación de conectividad y tolerancia a fallos.  
- Elaboración de documentación técnica profesional.  

---

## 3. Objetivos del Aprendizaje

### 3.1 Objetivo General
Diseñar e implementar una red empresarial funcional y escalable en Cisco Packet Tracer, integrando VLANs, VTP, STP y EtherChannel.  

### 3.2 Objetivos Específicos
1. Configurar VLANs con direccionamiento IP específico por departamento.  
2. Administrar VLANs mediante VTP con un switch servidor central.  
3. Evitar bucles y garantizar redundancia con STP (PVST).  
4. Implementar EtherChannel para aumentar ancho de banda.  
5. Validar el funcionamiento con pruebas de conectividad y comandos de verificación.  

---

## 4. Enunciado del Proyecto
La red empresarial incluye **5 áreas** con las siguientes VLANs y redes:  

- **Redacción Digital** → VLAN 18 → 192.168.18.0/24  
- **Análisis de Datos** → VLAN 28 → 192.168.28.0/24  
- **Infraestructura IT** → VLAN 38 → 192.168.38.0/24  
- **Seguridad** → VLAN 48 → 192.168.48.0/24  
- **Gerencia** → VLAN 58 → 192.168.58.0/24  

Adicionalmente, en un switch en modo transparente se creó la VLAN **Recepción 78**.  

---

## 5. Topología de Red

### 5.1 Topología General
![Topología General](imgs_area_red/TopGeneral.jpeg)

### 5.2 Backbone y Servidor VTP
![Backbone](imgs_area_red/AC.png)

### 5.3 Áreas de Red
- **Gerencia - Topologia de BUS**  
![Gerencia](imgs_area_red/G.png)

- **Infraestructura IT - Topologia de ANILLO**  
![Infraestructura IT](imgs_area_red/IT.png)

- **Análisis de Datos - Topologia de ARBOL**  
![Analisis Datos](imgs_area_red/RD.png)

- **Redacción Digital - Topologia de MALLA**  
![Redacción Digital](imgs_area_red/AD.png)

- **Recepción (Switch Transparente)**  
![Recepción](imgs_area_red/LOCAL.png)

---

## 6. Configuraciones

### 6.1 Configuración de VTP
#### Switch Servidor (SERVIDOR)
```bash
vtp domain C9_FIUComm
vtp mode server
vtp password proyecto12025
````

#### Switch Cliente

```bash
vtp domain C9_FIUComm
vtp mode client
vtp password proyecto12025
```

#### Switch Transparente

```bash
vtp mode transparent
vlan 78
 name RECEPCION
```

---

### 6.2 Configuración de VLANs

```bash
vlan 18
 name REDACCION_DIGITAL
vlan 28
 name ANALISIS_DATOS
vlan 38
 name INFRA_IT
vlan 48
 name SEGURIDAD
vlan 58
 name GERENCIA
```

---

### 6.3 Configuración de Troncales

```bash
interface range fa0/1-2
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 18,28,38,48,58
```

---

### 6.4 Configuración de Puertos de Acceso

```bash
interface fa0/3
 switchport mode access
 switchport access vlan 18
```

---

### 6.5 Configuración de STP

> Carné termina en **par (8)** → usar **PVST**

```bash
spanning-tree mode pvst
spanning-tree vlan 1-100 priority 24576
```

---

### 6.6 Configuración de EtherChannel

* **Ejemplo con LACP**

```bash
interface range fa0/4-6
 switchport mode trunk
 channel-group 1 mode active
```

* **Ejemplo con PAgP**

```bash
interface range fa0/7-9
 switchport mode trunk
 channel-group 2 mode desirable
```

---

### 6.7 Banner MOTD

```bash
banner motd #
Bienvenido a Gerencia - FIUComm_202103988
#
```

---

## 7. Pruebas y Validación

### 7.1 Pruebas de Conectividad

* Ping entre PCs de la misma VLAN → éxito.
* Apagado de enlaces → STP redirigió correctamente.
* Verificación de EtherChannel con `show etherchannel summary`.

### 7.2 Capturas

* `show vlan brief`
  ![VLAN Brief](imgs_area_red/SHVLAN.png)

* `show vtp status`
  ![VTP Status](imgs_area_red/VTPS.png)

* `show spanning-tree`
  ![STP](imgs_area_red/SST.png)

* `show etherchannel summary`
  ![EtherChannel](imgs_area_red/SETERS.png)

---

## 8. Presupuesto

| Equipo                              | Cantidad | Precio Unitario (Q) | Total (Q) |
| ----------------------------------- | :------: | ------------------: | --------: |
| Switch L3 Cisco Catalyst 3560 (24p) |     1    |               QXXXX |    QXXXXX |
| Switch L2 Cisco Catalyst 2960 (24p) |     X    |               QXXXX |    QXXXXX |
| PCs/Laptops                         |     X    |               QXXXX |    QXXXXX |
| Cableado UTP Cat6 (rollo 305 m)     |     X    |               QXXXX |    QXXXXX |
| **Total Aproximado**                |          |                     |    QXXXXX |

---

## 9. Direccionamiento IP de los Equipos

| Área / VLAN             | Dispositivo | Dirección IP | Máscara de Subred |
| ----------------------- | ----------- | ------------ | ----------------- |
| Redacción Digital (18)  | PC-RD1      |192.168.18.32 | 255.255.255.0     |
| Redacción Digital (18)  | Laptop-RD2  |192.168.18.2  | 255.255.255.0     |
| Redacción Digital (18)  | PC-RD3      |192.168.18.22 | 255.255.255.0     |
| Redacción Digital (18)  | Laptop-RD4  |192.168.18.30 | 255.255.255.0     |
| Redacción Digital (18)  | PC-RD5      |192.168.18.26 | 255.255.255.0     |
| Redacción Digital (18)  | PC-RD6      |192.168.18.15 | 255.255.255.0     |
| Redacción Digital (18)  | Laptop-RD7  |192.168.18.12 | 255.255.255.0     |
| Redacción Digital (18)  | PC-RD8      |192.168.18.5  | 255.255.255.0     |
| Análisis de Datos (28)  | Laptop-AD1  |192.168.18.23 | 255.255.255.0     |
| Análisis de Datos (28)  | Laptop-AD2  |192.168.18.21 | 255.255.255.0     |
| Análisis de Datos (28)  | PC-AD3      |192.168.18.29 | 255.255.255.0     |
| Análisis de Datos (28)  | PC-AD4      |192.168.18.31 | 255.255.255.0     |
| Análisis de Datos (28)  | Laptop-AD5  |192.168.18.25 | 255.255.255.0     |
| Análisis de Datos (28)  | PC-AD6      |192.168.18.10 | 255.255.255.0     |
| Análisis de Datos (28)  | Laptop-AD7  |192.168.18.7  | 255.255.255.0     |
| Análisis de Datos (28)  | PC-AD8      |192.168.18.14 | 255.255.255.0     |
| Infraestructura IT (38) | PC-IT1      |192.168.18.13 | 255.255.255.0     |
| Infraestructura IT (38) | PC-IT2      |192.168.18.17 | 255.255.255.0     |
| Infraestructura IT (38) | PC-IT3      |192.168.18.18 | 255.255.255.0     |
| Infraestructura IT (38) | PC-IT4      |192.168.18.8  | 255.255.255.0     |
| Infraestructura IT (38) | PC-IT5      |192.168.18.9  | 255.255.255.0     |
| Infraestructura IT (38) | PC-IT7      |192.168.18.33 | 255.255.255.0     |
| Infraestructura IT (38) | Laptop-IT8  |192.168.18.20 | 255.255.255.0     |
| Seguridad (48)          | Laptop-S1   |192.168.18.11 | 255.255.255.0     |
| Seguridad (48)          | PC-S2       |192.168.18.2  | 255.255.255.0     |
| Seguridad (48)          | PC-S3       |192.168.18.4  | 255.255.255.0     |
| Seguridad (48)          | Laptop-S4   |192.168.18.28 | 255.255.255.0     |
| Seguridad (48)          | PC-S5       |192.168.18.19 | 255.255.255.0     |
| Gerencia (58)           | PC-G1       |192.168.18.6  | 255.255.255.0     |
| Gerencia (58)           | PC-G2       |192.168.18.3  | 255.255.255.0     |
| Gerencia (58)           | PC-G3       |192.168.18.24 | 255.255.255.0     |
| Gerencia (58)           | Laptop-G4   |192.168.18.27 | 255.255.255.0     |
| Gerencia (58)           | Laptop-G5   |192.168.18.16 | 255.255.255.0     |
| Recepción (78)          | PC-Local1   |192.168.18.34 | 255.255.255.0     |
| Recepción (78)          | PC-Local2   |192.168.18.35 | 255.255.255.0     |
| Recepción (78)          | PC-Local3   |192.168.18.36 | 255.255.255.0     |

---

## 10. Conclusiones

* Se implementó una red escalable y segmentada.
* VTP simplificó la administración de VLANs.
* STP evitó bucles y mantuvo redundancia.
* EtherChannel aumentó el ancho de banda y tolerancia a fallos.

---

## 11. Recomendaciones

* Documentar todos los cambios de configuración en la red.
* Monitorear periódicamente los enlaces troncales y EtherChannels.
* Migrar a equipos físicos en producción para validar la solución.

---

