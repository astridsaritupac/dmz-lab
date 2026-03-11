
# Informe de configuración de DMZ con Cisco Packet Tracer


### 1. Objetivo del laboratorio

El propósito de este laboratorio fue diseñar e implementar una Zona Desmilitarizada (DMZ) funcional utilizando un router Cisco ISR. Se buscó garantizar la disponibilidad de un servicio web para usuarios externos mediante NAT Estático, manteniendo al mismo tiempo la integridad de la red interna a través de Listas de Control de Acceso (ACLs) que restringen el flujo de tráfico no deseado.

### 2. Topología implementada

La arquitectura de red diseñada para este laboratorio se basa en una estructura de tres niveles de confianza, segmentados físicamente a través de un router central que actúa como firewall y puerta de enlace.

- Cantidad de redes: 3 subredes lógicas independientes.

- Dispositivos usados: 1 Router ISR (2911), 3 Switches Cisco 2960, 2 PCs (Genérica) y 1 Servidor (Server-PT).

- Breve descripción de la función de cada zona:

    - Red Interna (LAN): Constituye la zona de mayor confianza de la organización, donde se ubican los usuarios locales (PC_Internal) y cuya integridad debe protegerse de accesos no autorizados.

    - Zona Desmilitarizada (DMZ): Segmento de seguridad intermedia donde reside el servidor web; está diseñado para ser accesible desde el exterior para servicios específicos (HTTP), pero aislado de la red interna.

    - Red Externa (Internet): Representa el segmento no confiable o público desde el cual los clientes externos (PC_External) solicitan acceso a los servicios publicados en la DMZ.



### 3. Plan de direccionamiento IP

Siguiendo los requerimientos del manual de la actividad, se aplicó el siguiente esquema de direccionamiento estático:

| Dispositivo             | IP               | Máscara           | Gateway           |
|-------------------------|------------------|-------------------|-------------------|
| PC_Internal             | 192.168.1.10     | 255.255.255.0     | 192.168.1.1       |
| Server_DMZ              | 192.168.2.10     | 255.255.255.0     | 192.168.1.1       |
| PC_External             | 192.168.3.10     | 255.255.255.0     | 192.168.1.1       |
| Router_FW Gi0/0 (LAN)   | 192.168.1.1      | 255.255.255.0     | N/A               |
| Router_FW Gi0/1 (DMZ)   | 192.168.2.1      | 255.255.255.0     | N/A               |
| Router_FW Gi0/2 (Ext)   | 192.168.3.1      | 255.255.255.0     | N/A               |


### 4. Configuración aplicada (resumen)

> En esta sección se detallan los comandos fundamentales ejecutados en el Router_FW para establecer la conectividad y las políticas de seguridad de la zona desmilitarizada:

- Configuración de Interfaces y Direccionamiento:
    Se asignaron las direcciones IP correspondientes a cada segmento y se habilitaron las interfaces mediante el comando no shutdown para permitir el paso de tráfico físico.

```bash
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
```

- Implementación de NAT Estático:
    Se definieron los dominios de NAT (inside para la DMZ y outside para la red externa) y se configuró un mapeo estático para traducir la IP privada del servidor a una IP pública accesible.

```bash
interface GigabitEthernet0/1
 ip nat inside
interface GigabitEthernet0/2
 ip nat outside
ip nat inside source static 192.168.2.10 192.168.3.1
```

- Configuración de Listas de Control de Acceso (ACLs):
    Se aplicaron filtros de seguridad para permitir únicamente el tráfico web entrante y garantizar el aislamiento de la red interna frente a la DMZ.

```bash
! Acceso Web desde el exterior
access-list 101 permit tcp any host 192.168.3.1 eq 80

! Aislamiento de DMZ hacia LAN con respuesta a tráfico web
access-list 102 permit tcp host 192.168.2.10 eq 80 any
access-list 102 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 102 permit ip any any

! Aplicación de reglas en interfaces
interface GigabitEthernet0/2
 ip access-group 101 in
interface GigabitEthernet0/1
 ip access-group 102 in
```

### 5. Verificaciones realizadas

Se validó el cumplimiento de los requisitos de conectividad obteniendo un resultado exitoso en todas las pruebas automáticas:

- Conectividad local: Ping exitoso entre dispositivos finales y sus respectivos gateways.

- Acceso Web Externo: La PC_External logró cargar la página del servidor web a través de la IP de NAT (192.168.3.1).

- Pruebas de Seguridad: Se confirmó el fallo de los pings desde la DMZ hacia la LAN y desde el Exterior hacia la DMZ (ICMP bloqueado), cumpliendo con las directivas de seguridad.

Resumen de estado:

- `ping` desde PC_Internal al router: ✅
- Acceso web desde PC_External: ✅
- Bloqueo de acceso desde DMZ a LAN: ✅
- Bloqueo de ping (ICMP) desde red externa: ✅


### 6. Conclusiones y recomendaciones

La implementación exitosa de este laboratorio demuestra la importancia del orden de las reglas en las ACLs (procesamiento top-down) para no bloquear involuntariamente el tráfico legítimo de retorno. Como recomendación técnica, es vital definir correctamente las interfaces ip nat inside y outside antes de aplicar las reglas de traducción para evitar errores de ruteo. Se aprendió que una DMZ correctamente configurada protege la infraestructura interna incluso si el servidor público llega a ser comprometido.


### 7. Capturas de evidencia

Todas las evidencias gráficas correspondientes a las pruebas de conectividad (ping), acceso mediante navegador web, tablas de traducción NAT y el estado de las ACLs configuradas, se encuentran recopiladas en el documento anexo en formato PDF titulado: "Punto_7-Capturas.pdf".