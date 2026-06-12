# ARP MitM — ARP Poisoning Attack
**Estudiante:** Enmanuel Feliz Soto | **Matrícula:** 20251402
**Institución:** ITLA | **Curso:** Seguridad en Redes | **Práctica:** P1

## 📹 Video Demostración
🔗 [▶ ARP MitM Attack — Ver en YouTube](https://youtu.be/q64Y0VaI00Y)
🔗 [Playlist completa NetSec](https://www.youtube.com/playlist?list=PLn9wGcsdOtleB6unDjCUvq4LdJYgd4TTj)

## 🎯 Objetivo del Laboratorio
Demostrar Man-in-the-Middle mediante envenenamiento ARP en una LAN simulada en PNetLab.

## 🎯 Objetivo del Script
Envenenar la caché ARP de víctima y gateway para interceptar todo el tráfico entre ambos.

## 🗺️ Topología
![Topología](https://raw.githubusercontent.com/Enmafs/EnmanuelFelizSoto_20251402_VTP_Attack_P2/main/topologia.png)

| Dispositivo | Rol | IP |
|-------------|-----|----|
| R1-CORE | Gateway | 14.2.0.1 |
| Docker atacante | ARP Poisoner VLAN10 | 14.2.0.10/25 |
| Docker víctima | Objetivo VLAN10 | 14.2.0.12/25 |

**Entorno:** PNetLab — Cisco IOL + Docker | **Base IP:** Matrícula 20251402 → 14.2.0.0

## ⚙️ Requisitos
```bash
pip install scapy
echo 1 > /proc/sys/net/ipv4/ip_forward
sudo python3 EnmanuelFelizSoto_20251402_ARP_MitM_P1.py
```

## 📋 Parámetros
| Parámetro | Descripción | Default |
|-----------|-------------|---------|
| `-i / --iface` | Interfaz | `eth0` |
| `-t / --target` | IP víctima | requerido |
| `-g / --gateway` | IP gateway | requerido |
| `--interval` | Segundos entre envíos | `2.0` |

## 🔧 Uso
```bash
sudo python3 EnmanuelFelizSoto_20251402_ARP_MitM_P1.py -i eth1 -t 14.2.0.12 -g 14.2.0.1
```

## 🛡️ Contramedida
```
SW(config)# ip dhcp snooping
SW(config)# ip arp inspection vlan 10,20,30
SW(config-if)# ip arp inspection trust
```

> ⚠️ Solo para uso en laboratorio controlado con contrato de ética firmado.
