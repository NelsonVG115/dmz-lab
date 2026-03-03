
# Informe de configuración de DMZ con Cisco Packet Tracer


### 1. Objetivo del laboratorio

> Explica brevemente qué se buscaba lograr con este laboratorio.

Diseñar e implementar una DMZ segura en Cisco Packet Tracer mediante configuraciones a un router Cisco ISR.


### 2. Topología implementada

- Cantidad de redes: 3 Redes
- Dispositivos usados: 3 Switches 2960, 2 PC's (Internal, External), 1 Server Web, 1 Router Cisco ISR
- Breve descripción de la función de cada zona (LAN, DMZ, Externa).



### 3. Plan de direccionamiento IP

| Dispositivo             | IP              | Máscara           | Gateway           |
|-------------------------|------------------|-------------------|-------------------|
| PC_Internal             |   192.168.1.10   |   255.255.255.0   |    192.168.1.1    |
| Server_DMZ              |   192.168.2.10   |   255.255.255.0   |    192.168.2.1    |
| PC_External             |   192.168.3.10   |   255.255.255.0   |    192.168.3.1    |
| Router_FW Gi0/0 (LAN)   |   192.168.1.1    |   255.255.255.0   |                   |
| Router_FW Gi0/1 (DMZ)   |   192.168.2.1    |   255.255.255.0   |                   |
| Router_FW Gi0/2 (Ext)   |   192.168.3.1    |   255.255.255.0   |                   |


### 4. Configuración aplicada (resumen)

INTERFACES

interface GigabitEthernet0/0
ip address 192.168.1.1 255.255.255.0

interface GigabitEthernet0/1
ip address 192.168.2.1 255.255.255.0
ip nat inside

interface GigabitEthernet0/2
ip address 192.168.3.1 255.255.255.0
ip nat outside

NAT

ip nat inside source static 192.168.2.10 192.168.3.1

ACL WAN

access-list 101 permit tcp any host 192.168.3.1 eq 80
access-list 101 deny ip any any

ACL DMZ

access-list 102 permit tcp 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255 established
access-list 102 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 102 permit ip any any



### 5. Verificaciones realizadas

Tras las configuraciones se logro el proposito establecido.
    • Ping desde LAN al gateway
    • Acceso a HTTP desde LAN a DMZ
    • Acceso HTTP desde red externa
    • Bloqueo de trafico no autorizado desde Internet

### 6. Conclusiones y recomendaciones


En este laboratorio se puso en practica lo aprendido para segmentar redes mediante una DMZ e implementar seguridad utilizando NAT y ACLs. Se dejo en evidencia el importante orden de las reglas en la configuración de un cortafuegos y de como pequeños errores podrían comprometer un sistema de redes en su plenitud.


![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)