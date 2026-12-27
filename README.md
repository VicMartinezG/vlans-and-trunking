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

---

## Topología y Tabla de Direccionamiento

`PC-A (F0/6)` ──── `S1 (F0/1)` ═══════ `(F0/1) S2` ──── `(F0/18) PC-B`

| Dispositivo | Interfaz                          | Dirección IP      | Máscara de subred | Gateway predeterminado |
| **S1** | VLAN 1 *(inicial)* / VLAN 99 *(final)* | `192.168.1.11`    | `255.255.255.0`   | N/D |
| **S2** | VLAN 1 *(inicial)* / VLAN 99 *(final)* | `192.168.1.12`    | `255.255.255.0`   | N/D |
| **PC-A** | NIC (`F0/6` → VLAN 10)               | `192.168.10.3`    | `255.255.255.0`   | `192.168.10.1` |
| **PC-B** | NIC (`F0/18` → VLAN 10)              | `192.168.10.4`    | `255.255.255.0`   | `192.168.10.1` |


## Desarrollo Paso a Paso

### Parte 1: Parámetros básicos y prueba inicial
1. Configurar hostname, contraseñas (`enable secret class`, `cisco` en consola/VTY), `service password-encryption`, banner MOTD, IP inicial en `VLAN 1`, apagado de puertos no usados y reloj en `S1` y `S2`.
2. Configurar las IP de `PC-A` y `PC-B` según la tabla.
3. **Pruebas iniciales (`ping`):** `PC-A` ↔ `PC-B` no deberían comunicarse si están en subredes/VLANs distintas sin enrutamiento; revisar también alcanzabilidad hacia `S1`/`S2` y anotar la causa (firewall, subred o falta de troncal).

### Parte 2: Crear VLANs y asignar puertos
1. Crear las VLANs en los switches:
   ```text
   S1(config)# vlan 10
   S1(config-vlan)# name Operations
   S1(config-vlan)# vlan 20
   S1(config-vlan)# name Parking_Lot
   S1(config-vlan)# vlan 99
   S1(config-vlan)# name Management
   S1(config-vlan)# vlan 1000
   S1(config-vlan)# name Native
   S1(config-vlan)# end
