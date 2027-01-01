# Laboratorio GRE over IPsec en GNS3

## Tareas

1. Configurar las interfaces de ISP1, ISP2, ISP3, C1 y C2 con IP estáticas.
2. Configurar OSPF en los ISP para comunicar las redes 8.8.8.0/24, 8.8.9.0/24, 8.8.10.0/24 y 8.8.11.0/24.
3. Configurar en C1 y C2 una ruta por defecto hacia su ISP.
4. Asignar IP estáticas a PC1 y PC2.
5. Configurar un túnel GRE entre C1 y C2 (red 192.168.0.0/30).
6. Proteger el túnel GRE con IPsec:
   - Fase 1 (ISAKMP): AES 256, SHA, clave precompartida, grupo DH 14.
   - Fase 2 (IPsec): ESP con AES 256 y SHA-HMAC, modo transporte.
7. Usar OSPF sobre el túnel para anunciar 10.1.1.0/24 y 10.1.2.0/24.
8. Verificar la conectividad y el cifrado.

## Direccionamiento

En los routers, e0 = GigabitEthernet0/0 y e1 = GigabitEthernet0/1.

| Equipo | Interfaz | Dirección IP | Conecta con |
|---|---|---|---|
| ISP1 | g0/0 | 8.8.8.2/24 | ISP2 |
| ISP1 | g0/1 | 8.8.10.1/24 | C1 |
| ISP2 | g0/0 | 8.8.8.1/24 | ISP1 |
| ISP2 | g0/1 | 8.8.9.1/24 | ISP3 |
| ISP3 | g0/0 | 8.8.9.2/24 | ISP2 |
| ISP3 | g0/1 | 8.8.11.1/24 | C2 |
| C1 | g0/0 | 8.8.10.2/24 | ISP1 |
| C1 | g0/1 | 10.1.1.1/24 | PC1 |
| C1 | Tunnel1 | 192.168.0.1/30 | C2 |
| C2 | g0/0 | 8.8.11.2/24 | ISP3 |
| C2 | g0/1 | 10.1.2.1/24 | PC2 |
| C2 | Tunnel1 | 192.168.0.2/30 | C1 |
| PC1 | e0 | 10.1.1.2/24 | Gateway 10.1.1.1 |
| PC2 | e0 | 10.1.2.2/24 | Gateway 10.1.2.1 |

## Configuración

Si C1 y C2 vienen del laboratorio IPsec site-to-site, ejecutar primero:

```
configure terminal
interface g0/0
 no crypto map VPN
exit
no crypto map VPN
no access-list 100
end
```

### ISP1

```
enable
configure terminal
hostname ISP1
interface g0/0
 ip address 8.8.8.2 255.255.255.0
 no shutdown
interface g0/1
 ip address 8.8.10.1 255.255.255.0
 no shutdown
router ospf 1
 network 8.8.8.0 0.0.0.255 area 0
 network 8.8.10.0 0.0.0.255 area 0
end
write memory
```

### ISP2

```
enable
configure terminal
hostname ISP2
interface g0/0
 ip address 8.8.8.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 8.8.9.1 255.255.255.0
 no shutdown
router ospf 1
 network 8.8.8.0 0.0.0.255 area 0
 network 8.8.9.0 0.0.0.255 area 0
end
write memory
```

### ISP3

```
enable
configure terminal
hostname ISP3
interface g0/0
 ip address 8.8.9.2 255.255.255.0
 no shutdown
interface g0/1
 ip address 8.8.11.1 255.255.255.0
 no shutdown
router ospf 1
 network 8.8.9.0 0.0.0.255 area 0
 network 8.8.11.0 0.0.0.255 area 0
end
write memory
```

### C1

```
enable
configure terminal
hostname C1
interface g0/0
 ip address 8.8.10.2 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.1.1.1 255.255.255.0
 no shutdown
ip route 0.0.0.0 0.0.0.0 8.8.10.1
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 14
crypto isakmp key Cisco123 address 8.8.11.2
crypto ipsec transform-set TS esp-aes 256 esp-sha-hmac
 mode transport
crypto ipsec profile PERFIL-GRE
 set transform-set TS
interface tunnel1
 ip address 192.168.0.1 255.255.255.252
 tunnel source g0/0
 tunnel destination 8.8.11.2
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel protection ipsec profile PERFIL-GRE
router ospf 1
 network 192.168.0.0 0.0.0.3 area 0
 network 10.1.1.0 0.0.0.255 area 0
end
write memory
```

### C2

```
enable
configure terminal
hostname C2
interface g0/0
 ip address 8.8.11.2 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.1.2.1 255.255.255.0
 no shutdown
ip route 0.0.0.0 0.0.0.0 8.8.11.1
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 14
crypto isakmp key Cisco123 address 8.8.10.2
crypto ipsec transform-set TS esp-aes 256 esp-sha-hmac
 mode transport
crypto ipsec profile PERFIL-GRE
 set transform-set TS
interface tunnel1
 ip address 192.168.0.2 255.255.255.252
 tunnel source g0/0
 tunnel destination 8.8.10.2
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel protection ipsec profile PERFIL-GRE
router ospf 1
 network 192.168.0.0 0.0.0.3 area 0
 network 10.1.2.0 0.0.0.255 area 0
end
write memory
```

### PC1

```
ip 10.1.1.2/24 10.1.1.1
save
```

### PC2

```
ip 10.1.2.2/24 10.1.2.1
save
```

## Verificación

| Desde | Comando | Resultado esperado |
|---|---|---|
| C1 | `ping 8.8.11.2` | Responde |
| C1 | `show ip interface brief` | Tunnel1 en up/up |
| C1 | `show ip ospf neighbor` | Un vecino por Tunnel1 |
| C1 | `show ip route` | 10.1.2.0/24 por Tunnel1 |
| PC1 | `ping 10.1.2.2` | Responde |
| PC1 | `trace 10.1.2.2` | 10.1.1.1, 192.168.0.2, 10.1.2.2 |
| C1 | `show crypto isakmp sa` | Estado QM_IDLE |
| C1 | `show crypto ipsec sa` | Aumentan los paquetes encrypt y decrypt |

## Detalles del laboratorio

- Simulador: GNS3
- 5 routers Cisco: ISP1, ISP2, ISP3, C1 y C2
- 2 VPCS: PC1 y PC2
