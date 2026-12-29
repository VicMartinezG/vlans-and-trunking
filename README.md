# vlans-and-trunking

# Configuración de VLAN y Enlaces Troncales (802.1Q)

## Resumen del proyecto
En este laboratorio se configuran redes VLAN y un enlace troncal **802.1Q** entre dos switches **Cisco Catalyst 2960** (`S1` y `S2`), migrando la administración de la VLAN 1 a la VLAN 99, asignando puertos de acceso para hosts (`PC-A` y `PC-B`), validando conectividad antes y después del enlace troncal y documentando el mantenimiento/eliminación de la base de datos de VLAN (`vlan.dat`).

### Objetivos
* Armar la topología y configurar parámetros básicos en `S1`, `S2`, `PC-A` y `PC-B`.
* Crear VLANs (10, 20, 99 y 1000) y asignar puertos de acceso y SVI de administración.
* Mantener asignaciones de puertos y depurar entradas/IDs de VLAN en la base de datos.
* Configurar el enlace troncal `F0/1` (primero con DTP y luego en modo troncal estático con VLAN nativa 1000).
* Verificar y eliminar `vlan.dat` como parte del procedimiento de inicialización.

## Topología y Tabla de Direccionamiento
`PC-A (F0/6)` ──── `S1 (F0/1)` ═══════ `(F0/1) S2` ──── `(F0/18) PC-B`

| Dispositivo | Interfaz                          | Dirección IP      | Máscara de subred | Gateway predeterminado |
| **S1** | VLAN 1 *(inicial)* / VLAN 99 *(final)* | `192.168.1.11`    | `255.255.255.0`   | N/D |
| **S2** | VLAN 1 *(inicial)* / VLAN 99 *(final)* | `192.168.1.12`    | `255.255.255.0`   | N/D |
| **PC-A** | NIC (`F0/6` → VLAN 10)               | `192.168.10.3`    | `255.255.255.0`   | `192.168.10.1` |
| **PC-B** | NIC (`F0/18` → VLAN 10)              | `192.168.10.4`    | `255.255.255.0`   | `192.168.10.1` |


## Desarrollo Paso a Paso
### Parte 1: Armar la red y verificar la conectividad inicial
Se aplicó la configuración base en `S1` y `S2` (con `S2` manteniendo activos `Fa0/1` y `Fa0/18` y apagando el resto de puertos no usados), se configuraron las IP en `PC-A` y `PC-B` y se ejecutaron las pruebas de ping iniciales.
   
   Switch> enable
   Switch# configure terminal
   Switch(config)# hostname S1
   S1(config)# no ip domain-lookup
   S1(config)# enable secret class
   S1(config)# service password-encryption
   S1(config)# banner motd #Acceso no autorizado prohibido.#
   
   S1(config)# line con 0
   S1(config-line)# password cisco
   S1(config-line)# login
   S1(config-line)# logging synchronous
   S1(config-line)# exit
   
   S1(config)# line vty 0 15
   S1(config-line)# password cisco
   S1(config-line)# login
   S1(config-line)# exit
   
   S1(config)# interface vlan 1
   S1(config-if)# ip address 192.168.1.11 255.255.255.0
   S1(config-if)# no shutdown
   S1(config-if)# exit
   
   S1(config)# interface range f0/2-5, f0/7-24, g0/1-2
   S1(config-if-range)# shutdown
   S1(config-if-range)# exit
   S1(config)# end

### Parte 2: Crear VLANs y asignar puertos
Se crearon las VLANs 10, 20, 99 y 1000 en ambos switches, se migró la IP de administración a Vlan99 retirándola de Vlan1 (evitando duplicidad en show ip interface brief) y se asignaron los puertos de los hosts a la VLAN 10.
   `En S1 y S2 (crear VLANs)`
   configure terminal
   vlan 10
    name Operations
   vlan 20
    name Parking_Lot
   vlan 99
    name Management
   vlan 1000
    name Native
   end
   
  `Migrar SVI de gestión a VLAN 99 (192.168.1.11 en S1; 192.168.1.12 en S2`
   configure terminal
   interface vlan 1
    no ip address
   interface vlan 99
    ip address 192.168.1.11 255.255.255.0
    no shutdown
   end
   
  `En S1 (PC-A en Fa0/6 -> VLAN 10)`
   configure terminal
   interface fastethernet 0/6
    switchport mode access
    switchport access vlan 10
   end
   
  `En S2 (PC-B en Fa0/18 -> VLAN 10)`
   configure terminal
   interface fastethernet 0/18
    switchport mode access
    switchport access vlan 10
   end
   
  `Verificación`
   show ip interface brief
   show vlan brief

### Parte 3: Mantener las asignaciones de puertos de VLAN y la base de datos de VLAN
En S1, se asignaron rangos a VLAN 99, se reasignaron Fa0/11 y Fa0/21 a VLAN 20, se limpió Fa0/24 y se probó crear y eliminar la VLAN 30.

   S1# configure terminal
   S1(config)# interface range f0/11-24
   S1(config-if-range)# switchport mode access
   S1(config-if-range)# switchport access vlan 99
   S1(config-if-range)# interface range f0/11, f0/21
   S1(config-if-range)# switchport access vlan 20
   S1(config-if-range)# end
   
   S1# configure terminal
   S1(config)# interface f0/24
   S1(config-if)# no switchport access vlan
   S1(config-if)# switchport access vlan 30
   S1(config-if)# exit
   S1(config)# no vlan 30
   S1(config)# interface f0/24
   S1(config-if)# no switchport access vlan
   S1(config-if)# end
   
   S1# show vlan brief

### Parte 4: Configurar un enlace troncal 802.1Q entre los switches
Primero se negoció el troncal con DTP (dynamic desirable) en Fa0/1 y luego se forzó a troncal estático (mode trunk) con VLAN nativa 1000 en ambos extremos.

  `Paso 1: DTP en Fa0/1 (S1)`
   S1# configure terminal
   S1(config)# interface fastethernet 0/1
   S1(config-if)# switchport mode dynamic desirable
   S1(config-if)# end
   
  `Paso 2: Troncal estático y VLAN nativa 1000 (en S1 y S2)`
   configure terminal
   interface fastethernet 0/1
    switchport mode trunk
    switchport trunk native vlan 1000
   end
   
  `Verificación y diagnóstico`
   show interfaces trunk
   show spanning-tree interface fastethernet 0/1
   show interface fastethernet 0/1
   ping 192.168.1.12

### Parte 5: Respaldo y eliminación de la base de datos de VLAN
Antes de limpiar la base de datos VLAN, se guardó la configuración en NVRAM y se exportaron los respaldos a configs/S1-running-config.txt y configs/S2-running-config.txt. Luego se inspeccionó la flash y se eliminó vlan.dat.

`Respaldo en NVRAM (S1 y S2) `
copy running-config startup-config
show startup-config

`Revisión y borrado de vlan.dat (cierre) `
show flash:
delete vlan.dat
show flash:
