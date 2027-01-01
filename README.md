# VPN entre dos sedes en GNS3: GRE, IPsec y GRE over IPsec

## Propósito

Este repositorio documenta laboratorios para aprender cómo conectar dos redes privadas a través de una red de proveedores. Se usa una misma topología con tres diseños, para comparar qué resuelve cada uno y qué limitaciones tiene.

## Objetivos

- Configurar direccionamiento IP, rutas por defecto y OSPF.
- Crear un túnel GRE y enrutar a través de él.
- Proteger el tráfico con IPsec.
- Verificar la conectividad y diagnosticar fallas.

## El problema

Las redes 10.1.1.0/24 y 10.1.2.0/24 son privadas (RFC 1918) y los routers de los proveedores no tienen rutas hacia ellas. Una VPN encapsula ese tráfico para transportarlo entre las direcciones públicas de C1 y C2.

## Topología

```mermaid
graph LR
    PC1[PC1<br>10.1.1.2] --- C1[C1]
    C1 ---|8.8.10.0/24| ISP1
    ISP1 ---|8.8.8.0/24| ISP2
    ISP2 ---|8.8.9.0/24| ISP3
    ISP3 ---|8.8.11.0/24| C2[C2]
    C2 --- PC2[PC2<br>10.1.2.2]
```

Las direcciones 8.8.x.x simulan la red pública dentro del laboratorio.

## Laboratorios

| Laboratorio | Qué demuestra | Guía |
|---|---|---|
| GRE | Enlace virtual con OSPF, sin cifrado | [Ver guía](GRE%20tunnel/laboratorio_gre_ospf.md) |
| IPsec site-to-site | Cifrado del tráfico entre dos LAN, sin interfaz de túnel | [Ver guía](IPsec%20VPN%20tunnel/laboratorio_ipsec_vpn.md) |
| GRE over IPsec | Enrutamiento dinámico y cifrado combinados | [Ver guía](GRE%20over%20IPsec/laboratorio_gre_over_ipsec.md) |

## Requisitos

- GNS3
- 5 routers Cisco IOSv con soporte de cifrado
- 2 VPCS

Las imágenes de Cisco IOS no se incluyen.

## Cómo usarlo

1. Crear la topología en GNS3.
2. Elegir un laboratorio y seguir su guía, usando una copia del proyecto para cada uno.
3. En los laboratorios con IPsec, reemplazar `<CLAVE_COMPARTIDA>` por una clave propia, igual en C1 y C2.
4. Ejecutar las pruebas de verificación.
5. Guardar con `write memory` en los routers y `save` en las VPCS.

## Alcance

Es un proyecto educativo en un entorno simulado. No es una configuración lista para producción.
