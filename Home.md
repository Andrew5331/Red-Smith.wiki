# Lab #1 - Red - Interconexión
 
## Resolviendo el desafío de la navegación por la red
 
**Integrantes:**
- Andrés Felipe Ramos
- Sara Velandia
- Juan Manuel Castro
## Objetivo
 
Diseñar, implementar y validar una topología de red que permita a la familia Smith acceder al servicio simulado de Netflix mediante Cisco Packet Tracer, integrando LAN, WLAN, WAN, Frame Relay, DNS y HTTP.
 
## Video de presentación
 
[Ver video en YouTube](https://youtu.be/iNk7im8mkP4?si=5eMF5KIadq57Ax6j)
 
## Arquitectura
 
La solución integra:
 
- LAN doméstica (`192.168.10.0/24`)
- WLAN mediante Access Point
- Router 2 (gateway de la casa)
- Router 7 (router de tránsito/proveedor)
- Cloud-PT con Frame Relay (DLCI 100)
- Router 8 (gateway del centro de datos)
- Red remota de servidores (`192.168.20.0/24`)
- Servidor DNS y servidor Netflix
## Flujo de comunicación
 
```
PC / Smartphone
      ↓
Switch1 / Access Point
      ↓
Router 2
      ↓
Router 7
      ↓
Cloud-PT (Frame Relay)
      ↓
Router 8
      ↓
Switch2
      ↓
DNS / Netflix
```
 
## Documentación
 
La documentación completa está organizada en las siguientes páginas:
 
1. [Introducción](./1.-Introducción)
2. [Diseño y elementos de red](./2.-Diseño-y-elementos)
3. [Direccionamiento y configuración](./3.-Direccionamiento-y-configuración)
4. [Servicios, protocolos y modelos](./4.-Servicios,-protocolos-y-modelos)
5. [Implementación y pruebas](./5.-Implementación-y-pruebas)
6. [Frame Relay y diagnóstico](./6.-Frame-Relay-y-diagnóstico)
7. [Problemas y soluciones](./7.-Problemas-y-soluciones)
8. [Actas y trabajo en equipo](./8.-Actas-y-trabajo-en-equipo)
9. [Declaración de IA y referencias](./9.-IA-y-referencias)
10. [Conclusiones](./10.-Conclusiones)
## Repositorio
 
El código, las actas, las evidencias y el archivo de Packet Tracer están disponibles en el [repositorio principal](https://github.com/Andrew5331/Red-Smith).
