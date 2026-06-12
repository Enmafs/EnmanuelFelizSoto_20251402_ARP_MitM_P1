# ARP MitM — ARP Poisoning Attack
**Estudiante:** Enmanuel Feliz Soto | **Matrícula:** 20251402
**Institución:** ITLA | **Curso:** Seguridad en Redes | **Práctica:** P1

## 📹 Video Demostración
🔗 [Ver en YouTube](https://www.youtube.com/playlist?list=PLn9wGcsdOtleB6unDjCUvq4LdJYgd4TTj)

## 🎯 Objetivo del Laboratorio
Demostrar un ataque Man-in-the-Middle mediante envenenamiento ARP sobre una red LAN simulada en PNetLab, interceptando tráfico entre víctima y gateway.

## 🎯 Objetivo del Script
Envenenar la caché ARP de la víctima y el gateway para posicionarse como intermediario (MitM) e interceptar todo el tráfico entre ambos.

## ⚙️ Requisitos
```bash
pip install scapy
sudo python3 EnmanuelFelizSoto_20251402_ARP_MitM_P1.py
```
- Python 3.x
- Scapy 2.5+
- Root/sudo
- IP forwarding habilitado: `echo 1 > /proc/sys/net/ipv4/ip_forward`

## 📋 Parámetros
| Parámetro | Descripción | Default |
|-----------|-------------|---------|
| `-i / --iface` | Interfaz de red | `eth0` |
| `-t / --target` | IP de la víctima | requerido |
| `-g / --gateway` | IP del gateway | requerido |
| `--interval` | Segundos entre envíos | `2.0` |

## 🔧 Uso
```bash
sudo python3 EnmanuelFelizSoto_20251402_ARP_MitM_P1.py -i eth1 -t 14.2.0.12 -g 14.2.0.1
```

## 🗺️ Topología de Red
| Dispositivo | Rol | IP |
|-------------|-----|----|
| R1-CORE | Router Core / Gateway | 14.2.0.1 |
| Docker (atacante) | Host atacante VLAN10 | 14.2.0.10/25 |
| Docker (víctima) | Host víctima VLAN10 | 14.2.0.12/25 |

**Entorno:** PNetLab con Cisco IOL + contenedores Docker

## 🛡️ Contramedida
```
SW(config)# ip dhcp snooping
SW(config)# ip arp inspection vlan 10,20,30
SW(config-if)# ip arp inspection trust
```

## 📁 Estructura
```
├── EnmanuelFelizSoto_20251402_ARP_MitM_P1.py
├── screenshots/
└── README.md
```

> ⚠️ Solo para uso en laboratorio controlado con contrato de ética firmado.
