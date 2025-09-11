# Manual TECNICO
A continuación, se presenta un proyecto de laboratorio de Redes de Computadoras 1 que se enfoca en el diseño e implementación de una red LAN para la empresa guatemalteca Constructiva S.A. La empresa, dedicada al diseño arquitectónico, planificación urbana y gestión de proyectos de construcción civil, ha experimentado un crecimiento acelerado que ha hecho necesaria una reestructuración operativa. Como parte de esta evolución, han inaugurado un nuevo edificio corporativo de tres niveles para consolidar a todos sus equipos de trabajo en un solo lugar.

El objetivo de este proyecto es diseñar e implementar una infraestructura de red LAN confiable y organizada para interconectar a los empleados y servidores internos en este nuevo edificio. El proyecto busca garantizar que cada área de trabajo pueda acceder a archivos compartidos, enviar y recibir correos internos y realizar respaldos automáticos a un servidor de archivos. Para lograr esto, se utilizará exclusivamente el simulador Cisco Packet Tracer y switches de capa 2 modelo 2960. Se deberán aplicar estándares de cableado estructurado TIA/EIA-568A y TIA/EIA-568B, asignar direcciones IP estáticas y configurar los switches para que toda la red sea capaz de comunicarse entre todos los dispositivos.

<br>

### Lista de Equipos y Direcciones de IP
| Equipo | Direcciones IP | 
|--------|----------------|
| PC1 | 192.168.88.1 |
| PC1 | 192.168.88.1 |
| PC2 | 192.168.88.2 |
| PC3 | 192.168.88.3 |
| PC4 | 192.168.88.4 |
| PC5 | 192.168.88.5 |
| PC6 | 192.168.88.6 |
| PC7 | 192.168.88.7 |
| PC8 | 192.168.88.8 |
| PC9 | 192.168.88.9 |
| PC10 | 192.168.88.10 |
| PC11 | 192.168.88.11 |
| PC12 | 192.168.88.12 |
| PC13 | 192.168.88.13 |
| PC14 | 192.168.88.14 |
| PC15 | 192.168.88.15 |
| PC16 | 192.168.88.16 |
| PC17 | 192.168.88.17 |
| PC18 | 192.168.88.18 |
| PC19 | 192.168.88.19 |
| PC20 | 192.168.88.20 |
| PC21 | 192.168.88.21 |
| PC22 | 192.168.88.22 |
| PC23 | 192.168.88.23 |
| PC24 | 192.168.88.24 |
| PC25 | 192.168.88.25 |
| PC26 | 192.168.88.26 |
| PC27 | 192.168.88.27 |
| PC28 | 192.168.88.28 |
| PC29 | 192.168.88.29 |
| PC30 | 192.168.88.30 |
| PC31 | 192.168.88.31 |
| PC32 | 192.168.88.32 |
| PC33 | 192.168.88.33 |
| PC34 | 192.168.88.34 |
| PC35 | 192.168.88.35 |
| PC36 | 192.168.88.36 |
| PC37 | 192.168.88.37 |
| PC38 | 192.168.88.38 |
| PC39 | 192.168.88.39 |
| PC40 | 192.168.88.40 |
| Laptop1 | 192.168.88.41 |
| Laptop2 | 192.168.88.42 |
| Laptop3 | 192.168.88.43 |
| Laptop4 | 192.168.88.44 |
| Laptop5 | 192.168.88.45 |
| Laptop6 | 192.168.88.46 |
| Laptop7 | 192.168.88.47 |
| Laptop8 | 192.168.88.48 |
| Laptop9 | 192.168.88.49 |
| Laptop10 | 192.168.88.50 |
| Laptop11 | 192.168.88.51 |
| Laptop12 | 192.168.88.52 |
| Laptop13 | 192.168.88.53 |
| Laptop14 | 192.168.88.54 |
| Laptop15 | 192.168.88.55 |
| Laptop16 | 192.168.88.56 |
| Laptop17 | 192.168.88.57 |
| Server1 | 192.168.88.58 |
| Server2 | 192.168.88.59 |
| Server3 | 192.168.88.60 |

<br>

### Lista de Comandos utilizados para configurar el Switch
| Comando | Descipción | 
|--------|----------------|
| enable | Para entrar al modo de usuario privilegiado. |
| configure terminal | Para acceder al modo de configuración global. |
| enable secret **[número de carné]** | Para establecer una contraseña cifrada para el modo de usuario privilegiado, use el comando enable secret seguido de su número de carné. |
| hostname **[nombre del switch]** | En el modo de configuración global, use el comando hostname seguido del nombre deseado para el switch. |
| exit | Para regresar al modo anterior. |
| write memory | Guarda la configuracion. |

<br>

### Capturas de la configuración de las VPCs

![PC1](imagenes%20VPCs/1.jpeg)
![PC29](imagenes%20VPCs/2.jpeg)
![PC24](imagenes%20VPCs/3.jpeg)
![PC18](imagenes%20VPCs/4.jpeg)
![Laptop1](imagenes%20VPCs/5.jpeg)
![Laptop11](imagenes%20VPCs/6.jpeg)
![Laptop13](imagenes%20VPCs/7.jpeg)
![PC34](imagenes%20VPCs/8.jpeg)
![PC40](imagenes%20VPCs/9.jpeg)
![Server2](imagenes%20VPCs/10.png)

<br>

### Capturas de pantalla de pings entre hosts

![PC13](imagenes%20ping/1.jpeg)
![PC19](imagenes%20ping/2.jpeg)
![PC26](imagenes%20ping/3.jpeg)
![PC10](imagenes%20ping/4.jpeg)
![PC12](imagenes%20ping/5.jpeg)
![Laptop9](imagenes%20ping/6.jpeg)
![Laptop13](imagenes%20ping/7.jpeg)
![PC33](imagenes%20ping/8.jpeg)
![PC37](imagenes%20ping/9.jpeg)
![Server1](imagenes%20ping/10.jpeg)