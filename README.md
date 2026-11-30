# Lab 1 · Red segmentada en Cisco Packet Tracer

Red de empresa con 3 VLANs, router-on-a-stick, DHCP, OSPF en área 0,
NAT con overload y 2 ACLs. 3 routers, 2 switches.

## Topología
![Topología](capturas/00-topologia.png)

## Direccionamiento
(tabla de VLANs y enlaces)

## Qué configuré
- VLANs 10/20/30 y trunks entre SW1, SW2 y R1
- DHCP en R1 para Administración y Ventas
- OSPF área 0 entre R1 y R2, ruta por defecto desde R2
- NAT con overload en R2
- ACL VENTAS-IN y ACL 10 (SSH solo desde Administración)

## Pruebas
| Prueba | Resultado | Captura |
| Admin → Server-Intranet | Responde | ![](capturas/06a-ping-admin-a-server-ok.png) |

## Problemas que tuve y cómo los resolví
- DHCP de Ventas no funcionaba: faltaba el pool VLAN20 en R1.
- `crypto key generate` no aceptaba `modulus 1024` en Packet Tracer:
  se resolvió con `general-keys modulus 1024`.

## Qué aprendí
- Diagnosticar por capas: cuando el DHCP de Ventas fallaba, probé con IP fija para descartar VLAN y trunk, y encontré que faltaba el pool de esa VLAN en R1.
- Verificar cada fase con los `show` (VLANs, trunks, OSPF, rutas, NAT) antes de pasar a la siguiente, para saber siempre dónde falla.
- Entender por qué el NAT es necesario (R3 no tiene ruta de vuelta a las redes privadas) y comprobar con pruebas que las ACL permiten y bloquean lo que deben.

## Archivos
- `lab1-red-segmentada.pkt`, `configs/`, `capturas/`
