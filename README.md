# Mini-SOC-Wazuh
Laboratorio SOC con Wazuh para monitorizacion y deteccion de eventos de seguridad

1. Introducción

En este proyecto he creado un pequeño laboratorio de ciberseguridad para aprender como funciona un SOC (Security Operations Center) utilizando Wazuh.

El objetivo ha sido instalar y configurar un servidor Wazuh,conectar un equipo Linux para monitorizarlo y realizar diferentes pruebas de seguridad para comprobar como se generan y analizan las alertas.

He utilizado maquinas virtuales y una red de laboratorio independiente para poder realizar las pruebas de forma controlada.

Este proyecto me ha permitido practicar tareas relacionadas con la monitorización de sistemas,la detección de actividades sospechosas y el analisis de eventos de seguridad.

## 2. Objetivos del proyecto

- Instalar y configurar Wazuh.
- Conectar un agente Debian 13 al servidor.
- Monitorizar eventos de seguridad.
- Detectar intentos de autenticacion SSH fallidos.
- Realizar pruebas de reconocimiento de red con Nmap.
- Comprobar la monitorizacion de integridad de archivos (FIM).
- Analizar los eventos desde el Dashboard de Wazuh.
- Configurar un router MikroTik CHR para gestionar la red local y proporcionar conectividad a Internet.
- Implementar Pi-hole como servidor DNS local para la resolucion de nombres y el filtrado de dominios.
- Configurar y documentar servicios de red como DHCP, NAT y NTP.

## 3. Entorno de trabajo

Para construir el laboratorio he utilizado las siguientes herramientas:

| Herramienta | Utilización |
|---|---|
| VMware Workstation | Virtualización de las maquinas |
| GNS3 | Diseño y simulación de la red |
| MikroTik CHR | Enrutamiento de la red |
| Ubuntu Server | Servidor Wazuh |
| Debian 13 | Equipo monitorizado |
| Kali Linux | Maquina para realizar pruebas |
| Wazuh 4.12.0 | Monitorizacion y deteccion de eventos |
| Pi-hole: | Servidor DNS utilizado para la resolucion de nombres y el filtrado de dominios.

## 4. Direccionamiento IP

La red del laboratorio utiliza el segmento 10.1.1.0/24.

| Equipo | Dirección IP |
|---|---|
| MikroTik CHR | 10.1.1.1 |
| Wazuh Server | 10.1.1.20 |
| Debian 13 | 10.1.1.10 |
| Kali Linux | 10.1.1.40 |
| Pi-Hole | 10.1.1.254 |
Las direcciones corresponden a la configuración del laboratorio.

## 5. Arquitectura del laboratorio

El laboratorio esta formado por varias maquinas virtuales conectadas mediante una red privada configurada en GNS3.

El servidor Wazuh centraliza la informacion recibida del agente instalado en Debian 13.Desde el Dashboard puedo consultar los eventos y analizar las alertas generadas durante las pruebas.

Kali Linux se utiliza para realizar pruebas controladas de reconocimiento y seguridad.

Pi-hole: servidor DNS local encargado de la resolucion de nombres y el filtrado de dominios en la red del laboratorio.


  

### Esquema de la infraestructura


                   

```text
                         INTERNET
                            |
                       MikroTik CHR
                        10.1.1.1
                            |
                    RED 10.1.1.0/24
                            |
       +--------------------+--------------------+
       |          |          |          |
       |          |          |          |
  Wazuh Server  Debian 13  Kali Linux  Pi-hole
   10.1.1.20    10.1.1.10  10.1.1.40  10.1.1.254
       |
       | 
  Wazuh Manager
       |
  Wazuh Indexer
       |
  Wazuh Dashboard

Debian 13 tiene instalado Wazuh Agent y se conecta al Wazuh Manager.
```

            
### Topologia del laboratorio en GNS3

La siguiente imagen muestra la infraestructura virtual del laboratorio, con los equipos y las conexiones de red configuradas en GNS3.
![Topologia GNS3](capturas/01-topologia-gns3.png)

### Infraestructura de virtualizacion

El laboratorio se ejecuta mediante VMware Workstation, donde se alojan las maquinas virtuales utilizadas para desplegar los distintos servicios y sistemas operativos. GNS3 se utiliza para diseñar y gestionar la topologia de red del laboratorio.
![Infraestructura de virtualizacion en VMware](capturas/32-topologia-vmware.png)

### Configuracion del router MikroTik CHR

El laboratorio utiliza un router MikroTik CHR con RouterOS v7.20, encargado de gestionar la conectividad entre la red local y la salida a Internet.
![Interfaces WAN y LAN del router MikroTik](capturas/24-mikrotik-interfaces.png)

La interfaz WAN (ether1) proporciona la conexion hacia Internet mediante DHCP, mientras que la interfaz LAN (ether2) conecta los dispositivos de la red local.

### Direccionamiento IP
La red LAN utiliza la direccion 10.1.1.1/24 como puerta de enlace.
![Direccionamiento IP del router MikroTik](capturas/25-mikrotik-ip-addresses.png)

### Servidor DHCP
El router dispone de un servidor DHCP para la asignacion automatica de direcciones IP a los dispositivos de la red local.
![Configuracion del servidor DHCP](capturas/26-mikrotik-dhcp.png)
#### DHCP Leases
La tabla DHCP Leases permite consultar las direcciones IP asignadas a los dispositivos de la red local y comprobar sus concesiones DHCP.
![Asignaciones DHCP del router MikroTik](capturas/31-mikrotik-dhcp-leases.png)


### Configuracion NAT
Se configura una regla NAT de tipo masquerade para permitir que los dispositivos de la red local puedan acceder a Internet a traves de la interfaz WAN.
![Configuracion NAT del router MikroTik](capturas/27-mikrotik-nat.png)

### Configuracion DNS
El router utiliza servidores DNS para la resolucion de nombres de dominio. Pi-hole proporciona el servicio DNS local y el filtrado de dominios a los dispositivos configurados para utilizarlo.
![Configuracion DNS del router MikroTik](capturas/28-mikrotik-dns.png)
![Configuracion DNS del router MikroTik](capturas/33-mikrotik-dns1.png)

### Tabla de rutas
El router dispone de una ruta por defecto que permite dirigir el trafico de la red local hacia la salida a Internet mediante la interfaz WAN.
![Tabla de rutas del router MikroTik](capturas/29-mikrotik-routes.png)

### Configuracion NTP
El servicio NTP permite sincronizar la hora del router con servidores horarios, manteniendo una referencia temporal coherente para los registros y eventos del laboratorio.
![Configuracion NTP del router MikroTik](capturas/30-mikrotik-ntp.png)



### Componentes principales

**Wazuh Server**

Es el servidor central del laboratorio.Recibe y analiza los eventos enviados por los agentes y permite consultar las alertas desde el Dashboard.

**Debian 13**

Es el equipo monitorizado.Tiene instalado Wazuh Agent,que recopila informacion del sistema y la envia al servidor.

**Kali Linux**
Se utiliza para realizar pruebas de seguridad controladas,como escaneos de red y pruebas de autenticacion.

**Pi-hole**
Proporciona el servicio DNS a los dispositivos de la red local y permite aplicar filtrado de dominios.
![Panel principal de Pi-hole](capturas/dashboard-pihole.png)
![Registro de consultas DNS de Pi-hole](capturas/pihole-query-log.png)


**MikroTik CHR**

Gestiona la comunicación y el enrutamiento entre los equipos de la red.

## 6. Instalacion y configuracion de Wazuh

### 6.1. Instalacion del servidor

Para instalar Wazuh he utilizado una maquina virtual con Ubuntu Server.

He instalado Wazuh 4.12.0 utilizando el asistente de instalación oficial,que permite desplegar los componentes principales de la plataforma.

### Instalacion de Wazuh Server

La siguiente captura muestra el resultado de la instalacion de Wazuh en el servidor Ubuntu.

![Instalacion de Wazuh](capturas/04-instalacion-wazuh-exitosa.png)

La instalación incluye:

- **Wazuh Manager:** recibe y analiza los eventos de seguridad.
- **Wazuh Indexer:** almacena e indexa los eventos.
- **Wazuh Dashboard:** permite visualizar la informacion y consultar las alertas.

Una vez terminada la instalacion,he comprobado que los tres servicios estuvieran activos y funcionando correctamente.

### Verificacion de servicios de Wazuh

Se comprobo que los servicios principales de Wazuh estaban activos y funcionando correctamente en el servidor.

### Verificacion de Wazuh Dashbord
![Servicios de Wazuh activos](capturas/07-status.wazuh-dashboard.png)

### Verificacion de Wazuh Manager
Se comprobo que el servicio Wazuh Manager se encuentra activo y funcionando correctamente.
![Wazuh Manager](capturas/05-wazuh-manager.png)

### Verificacion de Wazuh Indexer
Se comprobo que el servicio Wazuh Indexer se encuentra activo y funcionando correctamente.
![Wazuh Indexer](capturas/06-wazuh-indexer.png)

### 6.2. Acceso al Dashboard

Despues de completar la instalacion,he accedido a la interfaz web de Wazuh para comprobar que el panel de administracion funcionaba correctamente.
![Dashboard](capturas/Dashboard.png)

Desde el Dashboard puedo consultar los agentes conectados,revisar los eventos de seguridad y analizar las alertas generadas.

### 6.3. Configuracion del agente Debian 13

A continuacion,he instalado Wazuh Agent en una maquina virtual con Debian 13.
Se verifico que el agente Debian 13 esta conectado correctamente al servidor Wazuh y que su estado aparece como activo.

![WAZUH-AGENTE ACTIVO (capturas/wazuh-agente-activo.png)]

He configurado la conexion con el servidor Wazuh utilizando la direccin IP 10.1.1.20.
![IP-WAZUH](capturas/03-ip-WAZUH.png)

La dirección IP del equipo Debian es 10.1.1.10.
1[IP-DEBIAN-13](capturasIP-DEBIAN-13.png/)

Una vez realizado el registro,he comprobado desde el Dashboard que el agente aparecía conectado y activo.

![Agente Debian conectado](capturas/08-agente-debian-conectado.png)

### 6.4. Comprobación de funcionamiento

Para verificar la instalación he comprobado:

- El estado del Wazuh Manager.
- El estado del Wazuh Indexer.
- El estado del Wazuh Dashboard.
- La conexin entre el agente Debian y el servidor.
- La recepción de eventos desde el equipo monitorizado.
  
 ## 7. Pruebas de seguridad realizadas

Una vez que el servidor Wazuh y el agente Debian estuvieron funcionando correctamente,realice varias pruebas controladas para comprobar la capacidad de monitorizacion y deteccion del laboratorio.

### 7.1. Intentos de autenticacion SSH fallidos

Desde Kali Linux realice diferentes intentos de conexion SSH utilizando credenciales incorrectas.

El objetivo era comprobar si Wazuh podia registrar y mostrar los intentos de autenticación fallidos.

**Resultado:** Wazuh recibio eventos relacionados con los intentos de acceso fallidos,que pude consultar desde el Dashboard.

![Deteccion de intentos fallidos SSH](capturas/13-deteccion-intentos-fallidos-ssh.png)

### 7.2. Escaneo de red con Nmap

Utilice Nmap desde Kali Linux para realizar un escaneo del equipo Debian.
El objetivo era identificar los puertos y servicios que estaban disponibles en el equipo monitorizado.
Durante la prueba se identificaron servicios como SSH y SMB.
![Escaneo Kali-Linux](capturas/12-nmap-ecaneo-KALI.png)

**Resultado:** pude comprobar la exposición de servicios de red del equipo Debian y analizar la actividad generada durante el escaneo.


### 7.3. Monitorización de integridad de archivos (FIM)
Se ha realizado una prueba de File Integrity Monitoring (FIM) en el agente Debian 13 para comprobar la capacidad de Wazuh de detectar cambios en los archivos del sistema.

Para realizar la prueba se habilito la monitorizacion en tiempo real del directorio /etc y se modifico el archivo de prueba /etc/fim-prueba.txt.
![Deteccion de modificacion de archivos mediante FIM](capturas/20-deteccion-fim-modificacion.png)

Wazuh detecto correctamente la modificacion y genero un evento de integridad con los siguientes datos:

Agente: Debian-13

Direccion IP: 10.1.1.10

Archivo modificado: /etc/fim-prueba.txt

Regla: 550

Nivel de alerta: 7

Descripcion: Integrity checksum changed

Resultado: La prueba fue satisfactoria. Wazuh detecto el cambio realizado en el archivo y registro el evento en el modulo File Integrity Monitoring.

## 7.3.a Prueba de eliminacion de archivos (FIM)

Para completar las pruebas de integridad se elimino el archivo /etc/fim-prueba.txt desde el agente Debian 13.
![Deteccion de eliminacion de archivos mediante FIM](capturas/21-deteccion-fim-eliminacion.png)

Wazuh detecto correctamente la eliminacion y genero el siguiente evento:

Agente: Debian-13

Direccion IP: 10.1.1.10

Archivo eliminado: /etc/fim-prueba.txt

Regla: 553

Nivel de alerta: 7

Descripcion: File deleted.

Resultado: La prueba fue satisfactoria. Wazuh detecto y registro la eliminacion del archivo monitorizado.

### 7.4. Analisis de eventos mediante Threat Hunting

Utilice la sección Threat Hunting del Dashboard para consultar y analizar los eventos recibidos por Wazuh.
Esta herramienta permite filtrar eventos,revisar detalles y localizar actividad relacionada con posibles incidentes de seguridad.
![THREAT HUNTING](capturas/15-threat-hunting-eventos.png)

## 8. Resultados obtenidos

Despues de completar la configuracion y las pruebas, he conseguido:

- Instalar y poner en funcionamiento Wazuh 4.12.0.
- Conectar correctamente el agente Debian 13.
- Centralizar los eventos de seguridad en el servidor Wazuh.
- Detectar intentos de autenticacion SSH fallidos.
- Realizar un escaneo de reconocimiento de red con Nmap.
- Comprobar la monitorizacion de integridad de archivos mediante FIM, realizando pruebas de modificacion de archivos.
- Consultar y analizar eventos desde Threat Hunting.

El laboratorio funciona correctamente y permite realizar pruebas de monitorizacion y analisis de eventos de seguridad.

## 9. Conocimientos adquiridos

Durante este proyecto he adquirido experiencia practica en:

- Instalacion y configuracion de Wazuh.
- Administracion basica de Linux.
- Configuracion de agentes de monitorizacion.
- Analisis de eventos y alertas de seguridad.
- Monitorizacion de integridad de archivos (FIM).
- Reconocimiento de red con Nmap.
- Analisis de intentos de autenticacion SSH.
- Consulta y analisis de eventos desde Threat Hunting.
- Configuracion de redes virtuales.
- Uso de VMware Workstation y GNS3.

## 10. Conclusion

Con este proyecto he podido construir y configurar mi propio laboratorio de monitorizacion de seguridad utilizando Wazuh.

He aprendido a conectar diferentes equipos a un servidor centralizado, generar eventos de seguridad y consultar alertas para identificar posibles actividades sospechosas.

Ha sido una experiencia practica que me ha permitido reforzar mis conocimientos de Linux, redes y ciberseguridad, y dar un paso mas en mi formacion como tecnico de ciberseguridad.

## 11. Mejoras futuras

Como posibles ampliaciones del laboratorio, me gustaria:

- Integrar Suricata para monitorizar el trafico de red.
- Crear reglas de deteccion personalizadas.
- Incorporar mas equipos al sistema de monitorizacion.
- Mejorar el analisis y la respuesta ante incidentes.

---

**Proyecto personal:** Mini SOC con Wazuh  
**Version:** Wazuh 4.12.0  
**Entorno:** VMware Workstation y GNS3

## 12. Evidencias del laboratorio


![Topología del laboratorio](capturas/01-topologia-gns3.png)

![Instalación de Wazuh](capturas/04-instalacion-wazuh-exitosa.png)

![Dashboard de Wazuh](capturas/07-status.wazuh-dashboard.png)

![Wazuh Manager](capturas/05-wazuh-manager.png)

![Wazuh Indexer](capturas/06-wazuh-indexer.png)

![Agente Debian](capturas/08-agente-debian-conectado.png)

![WAZUH-AGENTE ACTIVO (capturas/wazuh-agente-activo.png)]

![Alertas SSH](capturas/13-deteccion-fuerza-bruta-ssh.png)

![Escaneo Kali-Linux](capturas/12-nmap-ecaneo-KALI.png)

![Deteccion de modificacion de archivos mediante FIM](capturas/20-deteccion-fim-modificacion.png)


![Deteccion de eliminacion de archivos mediante FIM](capturas/21-deteccion-fim-eliminacion.png)






