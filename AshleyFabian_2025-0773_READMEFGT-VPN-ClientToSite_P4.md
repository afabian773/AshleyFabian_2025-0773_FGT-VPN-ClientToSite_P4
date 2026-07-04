# Práctica P4 — VPN Client-to-Site con FortiGate

**Estudiante:** Ashley Fabian
**Matrícula:** 2025-0773
**Institución:** Instituto Tecnológico Las Américas (ITLA)
**Asignatura:** Configuración de VPN
**Bloque de direccionamiento:** 25.7.73.0/24

---

## Tabla de contenidos

1. [Objetivo](#objetivo)
2. [Topología](#topología)
3. [Direccionamiento IP](#direccionamiento-ip)
4. [Parámetros de configuración](#parámetros-de-configuración)
5. [Configuración paso a paso (FortiGate — GUI)](#configuración-paso-a-paso-fortigate--gui)
6. [Configuración del cliente (Kali Linux)](#configuración-del-cliente-kali-linux)
7. [Pruebas de conectividad](#pruebas-de-conectividad)
8. [Incidencias y soluciones](#incidencias-y-soluciones)
9. [Conclusión](#conclusión)

---

## Objetivo

Configurar una VPN **Client-to-Site (SSL-VPN)** en un dispositivo **FortiGate-VM64-KVM 7.0.9**, que permita a un usuario remoto autenticado establecer un túnel cifrado desde un cliente externo hacia la red LAN interna protegida por el FortiGate, y verificar el correcto funcionamiento del túnel mediante pruebas de conectividad (ping y traceroute).

A diferencia de una VPN Site-to-Site (que interconecta dos redes completas de forma permanente), la VPN Client-to-Site permite que un host individual (el "cliente remoto") se conecte bajo demanda a la red interna, autenticándose con credenciales de usuario, y recibiendo una dirección IP virtual dentro de un pool reservado para la sesión.

---

## Topología

```
                [SSL-VPN Client]
                  Kali Linux
                 25.7.73.195/28
                       |
                       |  (VMnet10 — Host-only, VMware)
                       |
                  [Cloud - GNS3]
                       |
                       |
                  port1 (WAN)
                25.7.73.193/28
              +-----------------+
              |  FortiGate-VM64 |
              |     KVM 7.0.9   |
              +-----------------+
                  port2 (LAN)
                25.7.73.225/27
                       |
                  [IOSvL2 Switch]
                       |
                     [PC1]
                25.7.73.226/27
```

> **Nota sobre el diseño:** el cliente remoto no puede representarse con un VPCS dentro de GNS3, ya que este no soporta una pila TCP/IP completa con capacidad de establecer un túnel SSL/TLS. Por ello, se utilizó una VM real (VMware) conectada al proyecto de GNS3 mediante un nodo **Cloud**, enlazado a una VMnet Host-only dedicada (`VMnet10`), simulando así el segmento "WAN/Internet" entre el cliente y el FortiGate.

**(Insertar aquí: captura de la topología completa en el lienzo de GNS3)**
![Topología completa](Topologia.png)

*Explicación: se muestra la topología completa del laboratorio, incluyendo el nodo Cloud vinculado a VMnet10, el FortiGate con sus interfaces port1 (WAN) y port2 (LAN), el switch IOSvL2, y el nodo PC1 representando un host de la red interna.*

---

## Direccionamiento IP

| Segmento | Subred | Rango de uso | Interfaz / Dispositivo |
|---|---|---|---|
| WAN (Cloud ↔ FortiGate) | 25.7.73.192/28 | .193 – .206 | port1 (FortiGate): .193 |
| LAN interna | 25.7.73.224/27 | .225 – .254 | port2 (FortiGate): .225 / PC1: .226 |
| Pool SSL-VPN (clientes remotos) | 25.7.73.208/29 | .209 – .214 | Asignación dinámica a clientes conectados |
| Cliente remoto (Kali) | 25.7.73.195/28 | — | eth2 (VMnet10) |

---

## Parámetros de configuración

| Parámetro | Valor |
|---|---|
| Tipo de VPN | SSL-VPN (Tunnel Mode) |
| Interfaz de escucha | port1 |
| Puerto de escucha | 10443 (se cambió del 443 por defecto, en conflicto con el puerto administrativo HTTPS) |
| Certificado de servidor | Fortinet_Factory (autofirmado, de fábrica) |
| Usuario local | fabian.vpn |
| Grupo de usuarios | SSLVPN_Group |
| Portal | full-access (modificado) |
| Split Tunneling | Enabled Based on Policy Destination |
| Pool de direcciones | SSLVPN_Pool (25.7.73.209 – 25.7.73.214) |
| Objeto de destino LAN | LAN_Interna (25.7.73.224/27) |
| Política de firewall | SSLVPN_to_LAN (ssl.root → port2, NAT desactivado) |

---

## Configuración paso a paso (FortiGate — GUI)

### 1. Asignación de IP a las interfaces (CLI, paso previo obligatorio)

```
config system interface
    edit port1
        set mode static
        set ip 25.7.73.193 255.255.255.240
        set allowaccess ping https http ssh
    next
end

config system interface
    edit port2
        set ip 25.7.73.225 255.255.255.224
        set allowaccess ping https http ssh
    next
end
```

*Nota: fue necesario ejecutar `set mode static` antes de asignar la IP a port1, ya que la interfaz venía configurada en modo DHCP por defecto.*

### 2. Creación del usuario local

Ruta: **User & Authentication → User Definition → Create New → Local User**

- Username: `fabian.vpn`
- Password: definida en el laboratorio (no incluida en este documento por seguridad)

**(Insertar aquí: captura de User Definition)**
![Usuario local creado](Userfabian.png)

*Explicación: se muestra el usuario local fabian.vpn, utilizado para autenticar la sesión SSL-VPN.*

### 3. Creación del grupo de usuarios

Ruta: **User & Authentication → User Groups → Create New**

- Name: `SSLVPN_Group`
- Type: Firewall
- Members: `fabian.vpn`

**(Insertar aquí: captura de User Groups)**
![Grupo SSL-VPN](GruopSSL.png)

*Explicación: el grupo SSLVPN_Group agrupa a los usuarios autorizados a utilizar el portal SSL-VPN, y es referenciado tanto en el mapeo de autenticación como en la política de firewall.*

### 4. Configuración del portal SSL-VPN

Ruta: **VPN → SSL-VPN Portals → full-access**

- Split Tunneling: habilitado ("Enabled Based on Policy Destination")
- Source IP Pools: `SSLVPN_Pool` (25.7.73.209 – 25.7.73.214)
- Se removió el pool genérico de fábrica (`SSLVPN_TUNNEL_ADDR1`), dejando únicamente el pool personalizado dentro del esquema 25.7.73.0/24.

**(Insertar aquí: captura de SSL-VPN Portals)**
![Portal SSL-VPN](Fullaccess.png)

*Explicación: configuración del portal full-access, mostrando el split tunneling habilitado y el pool de direcciones personalizado asignado a los clientes remotos.*

### 5. SSL-VPN Settings

Ruta: **VPN → SSL-VPN Settings**

- Listen on Interface(s): port1
- Listen on Port: 10443 (modificado desde 443 por conflicto con el puerto administrativo)
- Server Certificate: Fortinet_Factory
- Restrict Access: Allow access from any host
- Tunnel Mode Client Settings → Address Range: Specify custom IP ranges → `SSLVPN_Pool`
- Authentication/Portal Mapping: `SSLVPN_Group` → portal `full-access`

**(Insertar aquí: captura de SSL-VPN Settings)**
![SSL-VPN Settings](VPNsettings.png)

*Explicación: se observa el puerto de escucha personalizado (10443), el certificado asignado, y el mapeo de autenticación que vincula el grupo SSLVPN_Group con el portal full-access.*

### 6. Objeto de dirección para la LAN interna

Ruta: **Policy & Objects → Addresses → Create New**

- Name: `LAN_Interna`
- Type: Subnet
- IP/Netmask: 25.7.73.224/27
- Interface: port2

**(Insertar aquí: captura del objeto de dirección)**
![Objeto LAN_Interna](LanINterna.png)

*Explicación: este objeto de dirección es requerido por el sistema porque el split tunneling en modo "policy destination" no permite un destino "all" — necesita una subred específica en la política asociada.*

### 7. Política de firewall

Ruta: **Policy & Objects → Firewall Policy → Create New**

- Name: `SSLVPN_to_LAN`
- Incoming Interface: `ssl.root`
- Outgoing Interface: `port2`
- Source: `all` + grupo `SSLVPN_Group`
- Destination: `LAN_Interna`
- Schedule: always
- Service: ALL
- Action: ACCEPT
- NAT: desactivado

**(Insertar aquí: captura de la política de firewall)**
![Política SSLVPN_to_LAN](Firewallpolicy.png)

*Explicación: esta política permite el tráfico que ingresa por el túnel SSL-VPN (interfaz ssl.root), autenticado como parte de SSLVPN_Group, hacia la subred LAN_Interna, sin traducción de direcciones (NAT off) para preservar la IP real asignada por el pool VPN.*

### 8. Monitor de sesión SSL-VPN activa

Ruta: **VPN → Monitor SSL-VPN**

**(Insertar aquí: captura del monitor con la sesión activa)**
![Monitor SSL-VPN activo](SSLVPNMonitor.png)

*Explicación: se observa la sesión activa del usuario fabian.vpn, con la IP virtual asignada del pool (25.7.73.200 en la prueba realizada), confirmando que el túnel está correctamente establecido.*

---

## Configuración del cliente (Kali Linux)

Durante las pruebas se evaluaron dos rutas para el cliente remoto:

1. **FortiClient GUI (Windows y Linux):** en ambos sistemas operativos, la versión moderna de FortiClient (8.0 en Linux, 7.4 en Windows) restringe el uso de SSL-VPN standalone a menos que el equipo esté registrado a un servidor EMS (Endpoint Management Server), algo fuera del alcance de este laboratorio. Esto generó el error `SSLVPN is disabled while registered to EMS` en Linux, y un comportamiento de interfaz no funcional en Windows.
2. **openfortivpn (cliente CLI open-source) en Kali Linux:** solución adoptada finalmente, por ser estable, gratuita, y no depender de licenciamiento EMS.

### Instalación

```bash
sudo apt update
sudo apt install openfortivpn -y
```

### Conexión al túnel

```bash
sudo openfortivpn 25.7.73.193:10443 \
  --username=fabian.vpn \
  --password=************ \
  --no-routes \
  --insecure-ssl \
  --min-tls=1.0 \
  --trusted-cert 286efc05555bc05560acbbb14928b35b93b7da0e6a47e1a6701bc983704f1190
```

**Explicación de las banderas utilizadas:**

| Bandera | Motivo |
|---|---|
| `--no-routes` | Evita que openfortivpn cree automáticamente una ruta hacia el gateway del FortiGate a través de la interfaz de salida a Internet, lo cual causaba un `Connection reset by peer` al chocar con la ruta directa ya existente hacia el segmento WAN del laboratorio. |
| `--insecure-ssl` / `--min-tls=1.0` | El firmware del FortiGate 7.0.9 negocia con una versión de TLS más antigua que la exigida por defecto en Kali actual, causando `SSL routines::tlsv1 alert protocol version` sin estas banderas. |
| `--trusted-cert` | El certificado del portal SSL-VPN es autofirmado (Fortinet_Factory), por lo que se debe indicar explícitamente su huella SHA-256 para que el cliente confíe en él. |

**(Insertar aquí: captura de la terminal mostrando "Tunnel is up and running.")**
![Túnel establecido](openfortivpn.png)

Tras establecer el túnel, se agregó manualmente la ruta hacia la LAN interna (ya que se usó `--no-routes`):

```bash
sudo ip route add 25.7.73.224/27 dev ppp0
```

**(Insertar aquí: captura de `ip addr show ppp0`)**
![Interfaz ppp0](ppp.png)

*Explicación: la interfaz virtual ppp0 recibe la IP 25.7.73.200, correspondiente al pool SSLVPN_Pool configurado en el FortiGate, confirmando la correcta asignación de direccionamiento del túnel.*

---

## Pruebas de conectividad

Se utilizó `traceroute` en modo ICMP (`-I`), dado que el modo UDP por defecto no obtuvo respuesta del FortiGate ni del switch intermedio.

```bash
sudo traceroute -I 25.7.73.193      # Hacia el FortiGate (WAN del túnel)
sudo traceroute -I 25.7.73.226      # Hacia PC1 (LAN interna, a través del túnel)
```

**(Insertar aquí: captura de ambos traceroute)**
![Traceroute a través del túnel](sudotracertroutemenosI.png)

*Explicación: el traceroute hacia PC1 (25.7.73.226) muestra 2 saltos, confirmando que el tráfico atraviesa correctamente el recorrido Kali → túnel SSL-VPN → FortiGate → switch IOSvL2 → PC1. El traceroute hacia el propio FortiGate (25.7.73.193) confirma la llegada directa en 1 salto.*

Adicionalmente, se verificó la tabla ARP en el FortiGate para confirmar la visibilidad de Capa 2 del cliente en el segmento WAN:

```
get system arp
```

**(Insertar aquí: captura de la tabla ARP del FortiGate)**
![Tabla ARP FortiGate](FGT.png)

---

## Incidencias y soluciones

Durante el desarrollo de esta práctica se documentaron las siguientes incidencias técnicas, relevantes para futuras referencias:

| Incidencia | Causa | Solución |
|---|---|---|
| `Can't change dynamic IP` al configurar port1 | La interfaz estaba en modo DHCP por defecto | Ejecutar `set mode static` antes de asignar la IP |
| Conflicto de puerto 443 en SSL-VPN Settings | El puerto administrativo HTTPS ya usaba el 443 en la misma interfaz | Cambiar el puerto de escucha de la VPN a 10443 |
| `Destination address of split tunneling policy in invalid` | El split tunneling en modo "policy destination" no admite un destino `all` en la política de firewall | Crear un objeto de dirección específico (LAN_Interna) y usarlo como destino |
| `please set servercert in vpn.ssl.settings` | El servicio SSL-VPN no tenía certificado de servidor asignado | Asignar el certificado Fortinet_Factory en SSL-VPN Settings |
| No se podía acceder por HTTPS al GUI administrativo | Incompatibilidad del navegador con el certificado autofirmado / cifrado del firmware | Se utilizó HTTP para la administración durante el laboratorio |
| Tabla ARP vacía en el FortiGate / sin conectividad Capa 2 desde el cliente | GNS3 no estaba ejecutándose con privilegios de administrador, impidiendo que el nodo Cloud capturara/inyectara tráfico real en la interfaz VMnet10 del host | Ejecutar GNS3 como administrador |
| `SSLVPN is disabled while registered to EMS` (FortiClient 8.0, Linux) | La edición actual de FortiClient exige un servidor EMS para habilitar SSL-VPN standalone | Se descartó FortiClient GUI y se utilizó openfortivpn como cliente alternativo |
| FortiClient en Windows no respondía a ningún clic (Connect, Edit funcionaba parcialmente) | Comportamiento inestable de la aplicación, posiblemente relacionado al mismo mecanismo de verificación EMS | Se replicó la prueba en un cliente Linux (Kali) con resultado exitoso |
| `Connection reset by peer` al conectar con openfortivpn | El cliente intentaba crear automáticamente una ruta hacia el gateway VPN a través de la interfaz de salida a Internet (NAT), en conflicto con la ruta directa real | Uso de la bandera `--no-routes` |
| `SSL_connect: error:0A00042E` | Versión mínima de TLS negociada por defecto en Kali incompatible con el firmware del FortiGate | Uso de `--insecure-ssl --min-tls=1.0` |
| Certificado no confiable rechazado por openfortivpn | Certificado autofirmado (Fortinet_Factory) sin CA reconocida | Uso de `--trusted-cert` con el hash SHA-256 proporcionado por el propio error |
| `traceroute` sin respuesta (modo UDP) | El FortiGate/switch no respondían a los paquetes UDP por defecto de traceroute | Uso de `traceroute -I` (modo ICMP) |

---

## Conclusión

Se logró implementar exitosamente una VPN Client-to-Site tipo SSL-VPN en FortiGate-VM64-KVM 7.0.9, con autenticación local, split tunneling basado en política, y un pool de direcciones dedicado dentro del esquema de direccionamiento institucional (25.7.73.0/24). Si bien el cliente oficial FortiClient presentó limitaciones de licenciamiento (dependencia de EMS) tanto en Windows como en Linux, se validó una alternativa robusta mediante el cliente open-source `openfortivpn` en Kali Linux, logrando establecer el túnel y confirmar la conectividad de extremo a extremo hacia la red interna mediante pruebas de ping y traceroute en modo ICMP.

---

*Documento generado como parte de la Práctica P4 — VPN Client-to-Site. Repositorio: [enlace al repositorio de GitHub]*
