# Mini-SOC de laboratorio: Fase 0, laboratorio base

**Proyecto:** Mini-SOC de laboratorio: del evento en crudo a la detección correlada  
**Asignatura:** Monitorización de Eventos de Seguridad  
**Fase:** 0, laboratorio base  
**Periodo:** 16 al 17 de diciembre de 2026  
**Estado:** completada (pendiente de revisión un desfase de reloj en Windows, ver sección 8)

---

## 1. Objetivo de la fase

Disponer de una red aislada con 4 máquinas virtuales comunicadas entre sí, con la hora sincronizada y con un snapshot limpio de partida, para generar y recolectar eventos de seguridad sin riesgo para redes reales.

## 2. Plataforma y host

| Elemento | Valor |
|---|---|
| Hipervisor | VMware Workstation Pro (uso personal) |
| Host | Windows 11 Pro (build 26300), AMD Ryzen 5 7600X (6 núcleos / 12 hilos), 32 GB RAM |

**Decisión:** se usa VMware por ya estar familiarizado.

## 3. Arquitectura de red

```
        Red del laboratorio: VMnet3 (solo host, 10.10.10.0/24, sin DHCP)
 ┌────────────┬─────────────┬───────────────┬────────────┐
 │   siem     │  linux-srv  │ win-endpoint  │  attacker  │
 │ 10.10.10.10│ 10.10.10.20 │  10.10.10.30  │ 10.10.10.50│
 └────────────┴─────────────┴───────────────┴────────────┘
                         │
                 Host Windows (10.10.10.1)

 NAT (VMnet8): adaptador temporal para instalar software.
 Desconectado en los snapshots base; se reconecta solo para instalar.
```

- **VMnet3:** red de laboratorio de tipo *solo host*, subred 10.10.10.0/24, DHCP desactivado, con el adaptador virtual del host conectado (permite SSH desde Windows).
- **NAT (VMnet8):** segunda tarjeta en cada VM, solo para descargar paquetes.
- **Sin gateway** en la interfaz del laboratorio: la salida a internet solo es posible por la NAT, y el tráfico 10.10.10.0/24 va directo por la red aislada. Verificado con `ip route` en Linux.

## 4. Inventario de máquinas

| VM | Función | SO | Hostname | IP lab | Interfaz lab | Interfaz NAT | Recursos |
|---|---|---|---|---|---|---|---|
| `siem` | SIEM (Elastic Stack) y servidor NTP | Ubuntu Server 26.04 LTS | `siem` | 10.10.10.10 | `ens33` | `ens37` | 8 GB, 2 vCPU, 60 GB |
| `linux-srv` | Servidor Linux y sensor Suricata | Ubuntu Server 26.04 LTS | `linux-srv` | 10.10.10.20 | `ens33` | `ens34` | 6 GB, 2 vCPU, 25 GB |
| `win-endpoint` | Endpoint Windows (Sysmon, PowerShell) | Windows 11 Enterprise Evaluation 26H2 (build 26300.10251) | `win-endpoint` | 10.10.10.30 | `Ethernet0` | `Ethernet1` | 4 GB, 2 vCPU, 60 GB, vTPM |
| `attacker` | Atacante (laboratorio) | Kali Linux Rolling 2026.3 | `attacker` | 10.10.10.50 | `eth0` | `eth1` | 3 GB, 2 vCPU, 80 GB (máx.) |

Los nombres de interfaz **varían entre máquinas**: deben comprobarse siempre con `ip a` (Linux) o `Get-NetAdapter` (Windows).

## 5. Configuración aplicada

### Linux (Ubuntu Server)

- Instalación y actualización posterior con `apt update && apt upgrade`.
- OpenSSH instalado desde el instalador (autenticación por contraseña).
- IP estática del laboratorio con Netplan en `/etc/netplan/00-installer-config.yaml`. La tarjeta se identifica por MAC (`match: macaddress`) y se fija su nombre con `set-name`. La interfaz NAT queda con DHCP.

### Kali (attacker)

- Imagen prediseñada para VMware, con un segundo adaptador añadido en VMnet3.
- IP estática con NetworkManager (`nmcli`) sobre el perfil "Wired connection 1", asociado a `eth0`, sin gateway.
- Hostname `kali` y SSH habilitado.

### Windows (win-endpoint)

- Cuenta local creada desde las opciones de inicio de sesión del primer arranque.
- IP estática en `Ethernet0` (`Set-NetIPInterface -Dhcp Disabled` y `New-NetIPAddress`), sin gateway.
- VMware Tools instaladas y hostname cambiado a `win-endpoint`.

### Sincronización horaria

| Máquina | Cliente | Fuente | Estrato |
|---|---|---|---|
| `siem` | `chrony` | Internet con NTS (temporal) y reloj local como respaldo | 3 |
| `linux-srv` | `chrony` | 10.10.10.10 | 4 |
| `attacker` | `chrony` | 10.10.10.10 | 4 |
| `win-endpoint` | `w32time` | 10.10.10.10 | 4 |

- Configuración del servidor (`/etc/chrony/chrony.conf` en `siem`): `allow 10.10.10.0/24` y `local stratum 10`. La segunda línea permite que el `siem` siga ofreciendo su reloj cuando pierda internet, de modo que todas las máquinas mantengan la misma hora entre sí.
- `systemd-timesyncd` desactivado donde estaba activo, para que no compita con `chrony`.
- Zona horaria `Europe/Madrid` en todas las VMs.
- En las VMware Tools de las VMs se desactivó "Sincronizar la hora del invitado con la del host".
- **Orden de arranque recomendado:** primero `siem`, después el resto, y comprobar la sincronización antes de provocar eventos. Los eventos generados con el reloj desviado conservan esa hora y no se corrigen después.

## 6. Excepciones de seguridad creadas a propósito

| Fecha | Sistema | Cambio | Motivo |
|---|---|---|---|
| 17/12/2026 | `win-endpoint` | Regla de cortafuegos `Lab ICMPv4 In` (permite ping entrante) | Comprobar conectividad entre VMs |
| 17/12/2026 | `siem` | `ufw` inactivo, puerto UDP 123 abierto al servir hora | Laboratorio aislado |

_Se irán añadiendo las siguientes (WinRM, RDP, contraseñas débiles para la fuerza bruta...) con fecha y motivo._

## 7. Comprobaciones de la fase

- [x] `siem`, `linux-srv`, `win-endpoint` y `attacker` instaladas con IP estática en 10.10.10.0/24.
- [x] Conectividad por SSH desde el host a las VMs Linux y a Kali.
- [x] Ping cruzado entre las 4 máquinas.
- [x] Hora sincronizada con el `siem` como referencia (estratos 3 y 4).
- [x] Snapshot `00-base-limpia` en las 4 VMs, con la NAT desconectada.

## 8. Por qué el laboratorio está aislado

- **Contención del riesgo:** impide atacar por error sistemas reales y evita problemas legales. El laboratorio contiene herramientas ofensivas y configuraciones débiles deliberadas.
- **Control experimental:** sin tráfico ajeno, los logs solo contienen lo que se provoca, lo que permite validar las reglas de detección y medir falsos positivos.

## 9. Siguiente fase

**Fase 1, generación de eventos:** auditoría y registros ampliados en Windows, Sysmon con configuración XML, Module y Script Block Logging de PowerShell, y rsyslog y logrotate en Linux.
