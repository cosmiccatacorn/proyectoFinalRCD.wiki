# Documentación del Proyecto: Redes y Comunicación de Datos (#proyectoFinalRCD)

## 1. Visión General de la Arquitectura

El proyecto diseña e implementa una red corporativa multisitio que conecta dos sedes principales (**Bogotá** y **Madrid**) a través de una WAN IPv4 simulada (Nube de ISPs).

* **Sede Bogotá:** Red IPv6 pura administrada mediante la técnica *Router-on-a-Stick* \[3\] en `R1_BOG` sobre enlaces troncales 802.1Q con switches L2 (2960).

* **Sede Madrid:** Red IPv6 administrada mediante un Switch Multicapa (`MLSW1`, 3650) que resuelve el enrutamiento inter-VLAN mediante SVIs, conectándose al router de frontera (`R2_ESP`).

* **DMZ Centralizada:** Conectada a `R1_BOG`, aloja los servicios críticos (Web, DNS, Tracker).

* **Malla ISP (IPv4):** Red de 4 proveedores que combina enrutamiento OSPFv2 \[4\] y EIGRP \[5\] con redistribución mutua en los bordes.

* **Túnel Seguro (VPN IPsec IPv6-in-IPv4):** Permite encapsular \[8\] y cifrar mediante la arquitectura IPsec \[9\] el tráfico nativo IPv6 de las sedes a través de la infraestructura pública IPv4 \[11\].

* **Gestión SNMP:** Monitoreo IPv6 basado en RFC 1157 \[1\] y RFC 1213 \[2\], restringido de forma estricta a las VLANs *Internal* de cada sede.

* **Plataforma:** Simulado en Cisco Packet Tracer 9.0.1.

### 1.1 Metodología de Diseño

1. **Diseño estructurado:** Identificación de subredes, cantidad de hosts y direccionamiento según requerimientos.
2. **Direccionamiento:** Asignación de prefijos `/64` dentro de cada bloque `/48` \[11\] y enlaces `/30` en IPv4.
3. **Montaje:** Topología en Packet Tracer, configuración básica, VLANs y troncales 802.1Q \[3\].
4. **Servicios y enrutamiento:** DHCPv6 \[6\], SLAAC \[7\], DNS, HTTP/HTTPS, OSPFv2 \[4\], EIGRP \[5\], OSPFv3 \[10\] y rutas estáticas.
5. **Seguridad e interconexión:** Túnel IPv6-in-IPv4 \[8\], IPsec \[9\] y listas de control de acceso (ACLs).
6. **Gestión y aplicación:** SNMPv1 \[1\] y la solución Employee Tracker.
7. **Verificación:** Pruebas de conectividad y auditoría por servicio.

---

## 2. Diseño Estructurado y Esquema de Direccionamiento

### 2.1 Criterios de Diseño

**¿Cuántas subredes son necesarias?**

* **IPv6 (Total: 11 subredes `/64`) \[11\]:**
  * **DMZ:** 1 subred configurada en `Fa0/0` de `R1_BOG` (`2001:1200:EC11:10::/64`).
  * **Intranet BOG:** 4 subredes, una por subinterfaz 802.1Q \[3\] en `R1_BOG` (Guest: `EA11:10::/64`, Internal: `EA11:20::/64`, Server: `EA11:30::/64`, Nativa: `EA11:99::/64`).
  * **Intranet MAD:** 4 subredes, una por SVI en `MLSW1` (Guest: `EB21:10::/64`, Internal: `EB21:20::/64`, Server: `EB21:30::/64`, Nativa: `EB21:99::/64`).
  * **Enlace de Tránsito MAD:** 1 subred `R2_ESP ↔ MLSW1` (`2001:1200:EB21:1::/64`).
  * **Túnel VPN (Frontera Lógica):** 1 subred punto a punto lógica (`2001:1200:ED11:1::/64`).

* **IPv4 (Total: 7 subredes `/30`):**
  * **Fronteras:** `R1_BOG ↔ ISP_BOG` y `ISP_ESP ↔ R2_ESP`.
  * **Malla ISP:** `ISP_BOG ↔ ISP_FL`, `ISP_FL ↔ ISP_ESP`, `ISP_BOG ↔ ISP_NET`, `ISP_NET ↔ ISP_ESP`, `ISP_FL ↔ ISP_NET`.

**Direcciones Privadas y Públicas:**

* **IPv6:** Se utilizan direcciones *Global Unicast* (GUA) \[11\] para todas las redes corporativas y la DMZ. Las direcciones *Link-Local* (`fe80::/10`) son generadas de forma automática para gateways y vecindades de enrutamiento interno.
* **IPv4:** Todo el bloque ruteable del ISP y los enlaces WAN corporativos emplean direcciones públicas dentro del segmento `86.106.77.0/24`.

| Espacio Reservado | Asignación Original | Uso en la Solución |
| :--- | :--- | :--- |
| `2001:1200:EA11::/48` | Intranet BOG | VLANs 10, 20, 30 y 99 de Bogotá |
| `2001:1200:EC11::/48` | DMZ y enlaces ISP_BOG | DMZ (`EC11:10::/64`) |
| `2001:1200:ED11::/48` | Loopback | Túnel `R1_BOG ↔ R2_ESP` (`ED11:1::/64`) |
| `2001:1200:EB21::/48` | Intranet MAD | VLANs 10, 20, 30 y 99 de Madrid y enlace de tránsito |
| `2001:1200:ED21::/48` | Enlace ISP_ESP | *No utilizado* (interconexión resuelta en IPv4) |
| `86.106.77.0/24` | INTERNET | Enlaces `/30` de la nube ISP y bordes |

*Nota sobre la arquitectura WAN:* Los enlaces de frontera hacia el ISP se direccionan en IPv4 debido a que la nube WAN es exclusivamente IPv4. Los routers actúan como extremos del túnel IPv6-in-IPv4 \[8\], dejando el prefijo `ED21::/48` sin uso.

**Mecanismos de Asignación IPv6:**

* **VLAN Internal (Bogotá):** Dynamic Host Configuration Protocol for IPv6 (DHCPv6) *Stateful* \[6\]. El servidor opera en `R1_BOG` (pool `internal`) y la subinterfaz `Fa0/1.20` anuncia los flags M y O.
* **VLAN Guest (Bogotá):** Stateless Address Autoconfiguration (SLAAC) \[7\] mediante anuncios de router desde la subinterfaz `Fa0/1.10`.
* **Intranet Madrid:** Autoconfiguración y asignación de prefijos controlada desde `MLSW1`.
* **Servidores, Impresoras, Gateways y Equipos de Red:** Asignación estática manual.

---

### 2.2 Tablas de Subnetting

#### Subnetting IPv6 Nativo \[11\]

| Subred | Hosts | Prefijo de Red | Long. | Primera Dirección Útil | Método Asignación |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **DMZ** | 3 | `2001:1200:EC11:10::` | /64 | `2001:1200:EC11:10::1` | Estática |
| **BOG: Guest (VLAN 10)** | 2 | `2001:1200:EA11:10::` | /64 | `2001:1200:EA11:10::1` | SLAAC \[7\] |
| **BOG: Internal (VLAN 20)** | 2 | `2001:1200:EA11:20::` | /64 | `2001:1200:EA11:20::1` | DHCPv6 (Stateful) \[6\] |
| **BOG: Server (VLAN 30)** | 4 | `2001:1200:EA11:30::` | /64 | `2001:1200:EA11:30::1` | Estática |
| **BOG: Nativa (VLAN 99)** | 4 | `2001:1200:EA11:99::` | /64 | `2001:1200:EA11:99::1` | Estática |
| **MAD: Guest (VLAN 10)** | 2 | `2001:1200:EB21:10::` | /64 | `2001:1200:EB21:10::1` | SLAAC / DHCPv6 \[6\], \[7\] |
| **MAD: Internal (VLAN 20)** | 2 | `2001:1200:EB21:20::` | /64 | `2001:1200:EB21:20::1` | SLAAC / DHCPv6 \[6\], \[7\] |
| **MAD: Server (VLAN 30)** | 3 | `2001:1200:EB21:30::` | /64 | `2001:1200:EB21:30::1` | Estática |
| **MAD: Nativa (VLAN 99)** | 3 | `2001:1200:EB21:99::` | /64 | `2001:1200:EB21:99::1` | Estática |
| **Tránsito MAD (`R2 ↔ MLSW1`)** | 2 | `2001:1200:EB21:1::` | /64 | `2001:1200:EB21:1::1` | Estática |
| **Túnel VPN (`R1 ↔ R2`)** | 2 | `2001:1200:ED11:1::` | /64 | `2001:1200:ED11:1::1` | Estática \[8\] |

#### Direcciones Estáticas Clave

| Equipo | Interfaz / Rol | Dirección IPv6 |
| :--- | :--- | :--- |
| **Servidor Web** | DMZ | `2001:1200:EC11:10::10` |
| **Servidor DNS** | DMZ | `2001:1200:EC11:10::20` |
| `SW1` | SVI Vlan20 | `2001:1200:EA11:20::13` |
| `SW2` | SVI Vlan20 | `2001:1200:EA11:20::11` |
| `SW3` | SVI Vlan20 | `2001:1200:EA11:20::12` |
| `SW4` | SVI Vlan20 | `2001:1200:EB21:20::14` |
| `SW5` | SVI Vlan20 | `2001:1200:EB21:20::15` |
| `MLSW1` | Gi1/0/1 (Enlace a `R2_ESP`) | `2001:1200:EB21:1::2` |
| `R1_BOG` | Tunnel0 (Interfaz VPN) | `2001:1200:ED11:1::1` |
| `R2_ESP` | Tunnel0 (Interfaz VPN) | `2001:1200:ED11:1::2` |

#### Subnetting IPv4 (Red Proveedores WAN)

| Enlace de Conexión | Red / CIDR | Rango Ruteable (Hosts) | Broadcast |
| :--- | :--- | :--- | :--- |
| **`R1_BOG ↔ ISP_BOG`** | `86.106.77.0/30` | `.1` – `.2` | `.3` |
| **`ISP_BOG ↔ ISP_FL`** | `86.106.77.4/30` | `.5` – `.6` | `.7` |
| **`ISP_FL ↔ ISP_ESP`** | `86.106.77.8/30` | `.9` – `.10` | `.11` |
| **`ISP_BOG ↔ ISP_NET`** | `86.106.77.12/30` | `.13` – `.14` | `.15` |
| **`ISP_NET ↔ ISP_ESP`** | `86.106.77.16/30` | `.17` – `.18` | `.19` |
| **`ISP_FL ↔ ISP_NET`** | `86.106.77.20/30` | `.21` – `.22` | `.23` |
| **`ISP_ESP ↔ R2_ESP`** | `86.106.77.24/30` | `.25` – `.26` | `.27` |

---

## 3. Servicios, Enrutamiento y Seguridad

### Enrutamiento WAN y LAN

1. **Nube ISP (IPv4):** Se implementó OSPFv2 (Process 1, área 0) \[4\] en la zona inferior (`ISP_NET`) y EIGRP (AS 1) \[5\] en la zona superior (`ISP_FL`). Los routers de borde (`ISP_BOG` e `ISP_ESP`) realizan redistribución bidireccional de rutas entre ambos protocolos.
2. **Intranets (IPv6):** Bogotá y la DMZ ejecutan OSPFv3 \[10\] declarado directamente en las interfaces lógicas. Madrid utiliza rutas estáticas en `R2_ESP` y `MLSW1` que canalizan el tráfico corporativo y de DMZ directo hacia el túnel.

### Túnel VPN IPsec (IPv6-in-IPv4)

Para interconectar las sedes IPv6 sobre la WAN IPv4, se emplearon mecanismos de transición manual IPv6-in-IPv4 \[8\] complementados con la arquitectura de seguridad IPsec \[9\]:

* **ISAKMP (Fase 1):** Política con cifrado AES-256, autenticación por clave precompartida y grupo Diffie-Hellman 2 \[9\].
* **IPsec (Fase 2):** Transform-set (`TS-RCD`) aplicando `esp-aes 256` y `esp-sha-hmac` \[9\].
* **Túnel Lógico (`Tunnel0`):** Creado en modo `ipv6ip` \[8\], encriptando todo el payload IPv6 entre `R1_BOG` y `R2_ESP` a medida que cruza la nube IPv4.

### Listas de Control de Acceso (ACLs)

Aplicadas *inbound* en los gateways para aislar el tráfico por puertos de capa de transporte:

* **VLAN Guest:** Permite tráfico HTTP (TCP 80) hacia el servidor Web de la DMZ (`kcc.net`); deniega HTTPS (TCP 443) y bloquea completamente el protocolo SNMP (UDP 161/162).
* **VLAN Internal:** Exige HTTPS (TCP 443) para el servidor Web; bloquea HTTP (TCP 80). Permite SNMP (UDP 161) únicamente si el origen proviene de su propia VLAN *Internal* y con destino dentro de su prefijo `/48` local.

---

## 4. Aplicación de Telemetría: Employee Tracker

Demuestra la integración *end-to-end* del proyecto mediante una arquitectura de tres capas basada en sockets TCP:

```
[PC4 - BOG Internal]  ---> (TCP Stream) --->  [Tracker Server - DMZ]  ---> (Tunnel IPsec WAN) --->  [PC7 - MAD Internal]
(Captura Beacons BLE)                           (Relay Middleware)                                  (Dashboard Visual)
```

1. **PC4 (Bogotá):** Simula la captura de beacons Bluetooth de empleados (coordenadas X, Y) y envía el stream TCP.
2. **Tracker Server (DMZ):** Procesa los datos y los retransmite en tiempo real a la red de monitoreo.
3. **PC7 (Madrid):** Recibe la telemetría desencriptada desde el túnel IPsec \[8\], \[9\] y despliega el Dashboard con alertas de posición.

* *Nota de Transporte:* El flujo es bidireccional a nivel de transporte debido a los acuses de recibo (ACKs) de TCP en cada salto.

---

## 5. Gestión de Red (SNMPv1)

* **Configuración:** Siguiendo la especificación SNMPv1 \[1\] y los grupos de MIB-II \[2\] (como `sysName.0` y `sysContact.0`), se configuraron los agentes en routers y switches con comunidades `kccro` (Read-Only) y `kccrw` (Read-Write).
* **Aislamiento por ACL:** Evita que usuarios externos o de VLANs no autorizadas consulten las MIBs del equipo \[1\], \[2\].
* **Pruebas Exitosas:**
  * `PC2` (BOG Internal) ejecuta *Get* (`sysName.0`) sobre `R1_BOG` y `SW2`.
  * `PC6` (MAD Internal) ejecuta *Set* (`sysContact.0` = `"NOC-MAD"`) sobre `SW4`.
  * Peticiones desde VLAN Guest o cruzadas entre sedes expiran por descarte de la ACL (`SNMP request timed out`).

---

## 6. Principales Desafíos y Soluciones (por Capa TCP/IP)

### 1. Capa de Acceso a la Red

* **Troncal sin modo fijo:** En `SW1`, la interfaz Gi0/2 operaba en VLAN nativa 99 pero sin `switchport mode trunk` explícito. Aunque funcionaba por negociación DTP, la buena práctica exige forzar el modo troncal 802.1Q en ambos extremos \[3\].

### 2. Capa de Internet (IPv6 y Enrutamiento)

* **Switches L2 actuando como Routers IPv6 (reto resuelto):** `SW1`, `SW2` y `SW3` tenían habilitado `ipv6 unicast-routing`, por lo que enviaban anuncios de router (RA) \[7\] en la VLAN 20. Los PCs los tomaban erróneamente como puerta de enlace en lugar de `R1_BOG`, produciendo fallas de *Destination host unreachable*.
  * *Solución:* Ejecutar `no ipv6 unicast-routing` en los switches L2 y renovar el direccionamiento en los PCs.
* **Filtro apuntando a una ACL inexistente (reto resuelto):** Se configuró por error `ipv6 traffic-filter kccrw in` en `R1_BOG`. Al ser `kccrw` el nombre de la comunidad SNMP y no una ACL, el router permitió todo el tráfico y rompió las políticas Web.
  * *Solución:* Eliminar el filtro erróneo y vincular la lista extendida `ACL_BOG_INTERNAL`.
* **SNMP atravesando el túnel VPN:** Inicialmente, los gestores de Madrid podían consultar las MIBs \[2\] de los routers de Bogotá a través del túnel \[8\].
  * *Solución:* Restringir en las ACLs que el destino de SNMP solo sea el prefijo `/48` propio de cada sede.
* **Efecto "Primer Paquete Perdido":** Las primeras peticiones hacia destinos lejanos expiraban por el tiempo requerido para resolver la vecindad IPv6 \[11\] y la fase 1 de ISAKMP/IPsec \[9\].
  * *Solución:* Generar pings de calentamiento antes de ejecutar las pruebas formales.

### 3. Capa de Transporte y Aplicación

* **Naturaleza no orientada a conexión de SNMP (UDP):** Al operar sobre UDP (puerto 161) \[1\], la denegación por ACL no genera mensajes de rechazo (solo `timed out`). Fue necesario rastrear los descartes mediante el modo *Simulation* de Packet Tracer y revisar contadores con `show ipv6 access-list`.
* **Sin soporte de ACL en la comunidad SNMP en Packet Tracer:** El comando `snmp-server community` en el simulador no acepta el parámetro de ACL que admite IOS real \[1\]. Se debió trasladar la seguridad a las ACLs extendidas aplicadas en las interfaces de entrada (*inbound*).
* **Limitación del Switch Multicapa 3650:** `MLSW1` aceptaba la sintaxis SNMP, pero no entregaba las peticiones UDP al proceso interno en Packet Tracer. Se documentó la limitación y la gestión de Madrid se verificó sobre `SW4`, `SW5` y `R2_ESP`.

---

## 7. Conclusiones y Recomendaciones

### Conclusiones

1. **Conservación del Direccionamiento IPv6:** Los túneles manuales IPv6-in-IPv4 \[8\] combinados con IPsec \[9\] permiten interconectar redes IPv6 nativas \[11\] a través de infraestructuras WAN strictly IPv4 sin requerir NAT64 ni alterar el direccionamiento extremo a extremo.
2. **Redistribución y Eficiencia:** La redistribución mutua entre OSPFv2 \[4\] y EIGRP \[5\] en la malla ISP garantiza un enrutamiento robusto con caminos alternos en la WAN IPv4.
3. **Efectividad del Filtrado por Puerto:** Las ACLs extendidas aplicadas en el gateway de cada VLAN permitieron cumplir simultáneamente la segmentación Web (TCP 80/443), el control de gestión SNMP (UDP 161) \[1\] y el aislamiento administrativo entre sedes.

### Recomendaciones

* **Seguridad en Producción:** Implementar SNMPv3 para añadir autenticación y cifrado a las operaciones MIB \[1\], \[2\], ya que SNMPv1 transmite las comunidades en texto plano.
* **Estabilidad en Capa 2:** Fijar explícitamente `switchport mode trunk` \[3\] y deshabilitar DTP en todas las interconexiones entre switches.
* **Control de Anuncios RA:** Mantener desactivado el enrutamiento unicast en switches L2 para prevenir interferencias con los mecanismos DHCPv6 \[6\] y SLAAC \[7\].

---

## Referencias

\[1\] J. Case, M. Fedor, M. Schoffstall y J. Davin, "A Simple Network Management Protocol (SNMP)," RFC 1157, IETF, may. 1990.

\[2\] K. McCloghrie y M. Rose, "Management Information Base for Network Management of TCP/IP-based internets: MIB-II," RFC 1213, IETF, mar. 1991.

\[3\] *IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks*, IEEE Std 802.1Q-2018, 2018.

\[4\] J. Moy, "OSPF Version 2," RFC 2328, IETF, abr. 1998.

\[5\] D. Savage, J. Ng, S. Moore, D. Slice, P. Paluch y R. White, "Cisco's Enhanced Interior Gateway Routing Protocol (EIGRP)," RFC 7868, IETF, may. 2016.

\[6\] T. Mrugalski *et al.*, "Dynamic Host Configuration Protocol for IPv6 (DHCPv6)," RFC 8415, IETF, nov. 2018.

\[7\] S. Thomson, T. Narten y T. Jinmei, "IPv6 Stateless Address Autoconfiguration," RFC 4862, IETF, sep. 2007.

\[8\] E. Nordmark y R. Gilligan, "Basic Transition Mechanisms for IPv6 Hosts and Routers," RFC 4213, IETF, oct. 2005.

\[9\] S. Kent y K. Seo, "Security Architecture for the Internet Protocol," RFC 4301, IETF, dic. 2005.

\[10\] R. Coltun, D. Ferguson, J. Moy y A. Lindem, "OSPF for IPv6," RFC 5340, IETF, jul. 2008.

\[11\] S. Deering y R. Hinden, "Internet Protocol, Version 6 (IPv6) Specification," RFC 8200, IETF, jul. 2017.